import os
from google import genai
from google.genai import types
# from dotenv import load_dotenv
import gradio as gr

# load_dotenv()
# GEMINI_API_KEY = os.getenv("YOUR_API_KEY")

client = genai.Client(api_key="AIzaSyDoaDqR1talhZKLZ5oa8aoySd1pCvr2oCY")

languages = {
    "Hindi": "Translate the given sentence into Hindi.",
    "Telugu": "Translate the given sentence into Telugu.",
    "French": "Translate the given sentence into French."
}

def language_translator(question, language):
    system_prompt = languages[language]

    response = client.models.generate_content(
        model="gemini-2.5-flash",
        config=types.GenerateContentConfig(
            system_instruction=system_prompt,
            temperature=0.3,
            max_output_tokens=2000
        ),
        contents=question
    )
    return response.text

demo = gr.Interface(
    fn=language_translator,
    inputs=[
        gr.Textbox(lines=10, placeholder="Ask Questions", label="Questions"),
        gr.Radio(choices=list(languages.keys()), value="Hindi", label="Personality")
    ],
    outputs=gr.Textbox(lines=10, label="Response"),
    title = "Language Translator",
    description="Enter the text to translate"
)

demo.launch(debug=True, server_name="0.0.0.0", root_path="/gradio")
