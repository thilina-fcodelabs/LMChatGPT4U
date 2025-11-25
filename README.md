# Let Me ChatGPT That For You

A simple, modern web tool that generates shareable ChatGPT links for any question.

> [!TIP]
> **Try it live:** [https://thilina-fcodelabs.github.io/LMChatGPT4U/](https://thilina-fcodelabs.github.io/LMChatGPT4U/)

## Features

- **Clean, minimal UI** with a dark theme and teal accents
- **One-click generation** of ChatGPT URLs from any question
- **Easy copy functionality** with visual feedback
- **Responsive design** that works on all devices
- **No dependencies** - pure HTML, CSS, and JavaScript

## Usage

1. Open `index.html` in your browser
2. Type your question in the text area
3. Click **Generate Link** (or press `Ctrl/Cmd + Enter`)
4. Click **Copy** to copy the generated URL to your clipboard
5. Share the link with anyone!

## How It Works

The tool takes your question and converts it into a ChatGPT URL format:

```
Input:  How do I center a div in CSS?
Output: https://chat.openai.com/?q=How+do+I+center+a+div+in+CSS%3F
```

When someone opens the generated link, ChatGPT will automatically load with your question pre-filled.

## Development

This is a static single-page website with no build process required.

```bash
# Simply open in browser
open index.html

# Or serve locally with any static server
npx serve .
```

## License

MIT
