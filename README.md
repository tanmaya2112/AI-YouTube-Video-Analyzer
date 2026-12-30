# 🎥 AI YouTube Video Analyzer

An AI-powered YouTube Video Analyzer built using **Python, Agno, Groq, and Streamlit**. This application analyzes YouTube videos and generates structured, easy-to-understand reports containing video overviews, topic-wise summaries, important timestamps, and key learning points.

The project uses an AI agent integrated with YouTube tools to extract and organize video content, helping users understand lengthy videos more efficiently.

## 🚀 Features

- **Video Overview:** Provides a summary of the video's content, type, and structure.
- **Timestamp Generation:** Identifies important sections and major topic transitions with meaningful timestamps.
- **Topic-wise Analysis:** Organizes video content into related topics and sections.
- **Key Learning Points:** Highlights important concepts, explanations, and takeaways.
- **Content Classification:** Identifies video categories such as tutorials, lectures, reviews, and educational content.
- **Interactive Web Interface:** Provides a simple and user-friendly interface built with Streamlit.
- **AI-Powered Analysis:** Uses Groq-hosted LLMs through the Agno framework to generate intelligent video analysis.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Agno | AI agent development framework |
| Groq | LLM inference |
| YouTubeTools | YouTube content extraction |
| Streamlit | Web application interface |
| python-dotenv | Environment variable management |

## 📖 How It Works

1. The user enters a YouTube video URL into the Streamlit interface.
2. The application sends the video URL to the AI agent.
3. The Agno framework manages the AI agent and its tools.
4. YouTubeTools retrieves accessible video content, such as transcripts.
5. The Groq-powered language model analyzes the extracted content.
6. The application displays a structured analysis report through Streamlit.

## 📊 Sample Analysis Output

The generated report can include:

- **Video Overview:** General introduction and purpose of the video.
- **Video Type:** Tutorial, educational lecture, review, or other category.
- **Timestamps:** Important sections with start and end times.
- **Detailed Summaries:** Explanation of the content covered in each section.
- **Key Takeaways:** Important information and concepts from the video.



## ⚠️ Limitations

- Analysis depends on the availability and accessibility of video transcripts or captions.
- Videos without accessible transcripts may not be analyzed successfully.
- Timestamp accuracy depends on the extracted transcript and the information provided to the AI model.
- The application does not guarantee visual analysis of video frames.




⭐ If you find this project useful, consider giving it a star!

**Built with Python, Agno, Groq, and Streamlit.**