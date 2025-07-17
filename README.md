# Chat with PDF

A TypeScript application that allows you to chat with PDF documents using Google's Gemini 2.0 Flash model through Genkit.

## Features

- 📄 Parse PDF files and extract text content
- 🤖 Interactive chat interface with Gemini 2.0 Flash
- 💬 Continuous conversation about PDF content
- 🔧 Command-line interface with custom prompts
- 🔐 Secure API key management with environment variables

## Prerequisites

- Node.js (v16 or higher)
- npm
- Google AI API key (Gemini)

## Installation

1. Clone or download the project
2. Navigate to the project directory:
   ```bash
   cd chat-with-a-pdf
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

4. Set up your environment variables:
   - Create a `.env` file in the `src` directory
   - Add your Gemini API key:
     ```
     GEMINI_API_KEY="your-api-key-here"
     ```

## Usage

### Basic Usage

```bash
npm run dev <pdf-filename>
```

Example:
```bash
npm run dev src/document.pdf
```

### With Custom Prompt

```bash
npm run dev <pdf-filename> "your custom prompt"
```

Example:
```bash
npm run dev src/document.pdf "Help me understand this research paper"
```

### Interactive Chat

Once the application starts:
1. The PDF content will be loaded and parsed
2. You'll see: "You're chatting with Gemini. Ctrl-C to quit."
3. Type your questions about the PDF content
4. Press Enter to send your message
5. The AI will respond based on the PDF content
6. Continue the conversation as needed
7. Press Ctrl+C to exit

## Project Structure

```
chat-with-a-pdf/
├── src/
│   ├── index.ts          # Main application file
│   ├── .env              # Environment variables
│   └── [your-pdf-files]  # Place your PDF files here
├── package.json          # Dependencies and scripts
└── README.md            # This file
```

## Dependencies

- **@genkit-ai/googleai**: Google AI integration for Genkit
- **genkit**: AI framework for building applications
- **pdf-parse**: PDF parsing library
- **dotenv**: Environment variable management
- **tsx**: TypeScript execution (dev dependency)

## How It Works

1. **PDF Loading**: The application reads the specified PDF file using `pdf-parse`
2. **Context Creation**: PDF content is used as context for the AI model
3. **AI Configuration**: Genkit is configured with Google AI plugin and Gemini 2.0 Flash model
4. **Chat Interface**: A readline interface enables interactive conversation
5. **Continuous Chat**: The application maintains conversation context until terminated

## Error Handling

The application includes error handling for:
- Missing PDF filename arguments
- PDF parsing errors
- API key configuration issues
- Genkit interaction errors

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `GEMINI_API_KEY` | Your Google AI API key for Gemini | Yes |

## Getting Your API Key

1. Visit [Google AI Studio](https://aistudio.google.com/)
2. Create or select a project
3. Generate an API key
4. Add it to your `.env` file

## Troubleshooting

### "Please pass in the API key" Error
- Ensure your `.env` file is in the `src` directory
- Verify the API key is correctly formatted in the `.env` file
- Check that the API key is valid and active

### PDF Parsing Issues
- Ensure the PDF file exists and is readable
- Check file permissions
- Verify the PDF is not corrupted

### Command Not Found
- Make sure you're in the correct directory (`chat-with-a-pdf`)
- Run `npm install` to ensure all dependencies are installed

## License

ISC

## Contributing

Feel free to submit issues and enhancement requests!
