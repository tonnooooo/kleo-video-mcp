# Kleo AI: video MCP server

Order a whole narrated film from inside ChatGPT, Claude, Cursor or any other MCP client. Script, scenes, narrator, music and edit, in one MP4. You see the exact price before anything is made, and you pay per film.

```
https://mcp.kleooai.com/mcp
```

Streamable HTTP, OAuth 2.1. There is nothing to install and no key to copy.

## Connect

**ChatGPT**: open [Plugins](https://chatgpt.com/plugins), press the plus, choose *Add custom MCP server*, name it Kleo and paste the address. The option depends on your plan.

**Claude**: Connectors, Add custom connector, name it Kleo and paste the address.

**Claude Code**

```bash
claude mcp add --transport http kleo https://mcp.kleooai.com/mcp
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "kleo": { "url": "https://mcp.kleooai.com/mcp" }
  }
}
```

VS Code, Gemini CLI, Windsurf, OpenCode and Grok: [the steps for each one](https://kleooai.com/connect/).

## Ask

> Use Kleo to make a 30-second film about a baker who opens her shop for the last time. Realistic, one calm narrator, quiet music. Show me the story and the price first.

The assistant shows the story and the price. Nothing is charged until you say yes. A film usually takes 25 to 35 minutes, and the link arrives in the chat.

## What a film costs

| Length | Credits | With the $40 pack |
| --- | --- | --- |
| 15 seconds | 20 | $8 |
| 30 seconds | 35 | $14 |
| 1 minute | 70 | $28 |
| Drawn film, up to 20 seconds | 5 | $2 |

Credits are bought once: $6 for 10, $16 for 35, $40 for 100. They never expire, and no monthly plan is needed. In most countries a new account gets 5 credits without a card. If a film cannot be made, its credits come back.

## Tools

| Tool | What it does |
| --- | --- |
| `kleo_adapt_prompt` | Reads the request, asks for what is missing, returns the treatment |
| `kleo_upload_link` | A link to add your own photos, up to 8 |
| `kleo_storyboard_guide` | How to write the scenes and the shots |
| `kleo_create_video` | States the exact credits, then starts the film |
| `kleo_get_job`, `kleo_wait_for_video` | Progress |
| `kleo_get_result` | The links to the finished film |
| `kleo_cancel_job` | Stops it and gives back the credits it had not spent |
| `kleo_account` | Credits on the account |

[Every tool and argument](https://kleooai.com/video-generation-mcp/)

## The same account in the browser

[Kleo AI](https://app.kleooai.com/) is also a studio in the browser: video clips with Seedance, Kling, Wan and others, pictures, voices, music, and films of up to 15 minutes made scene by scene.

- [AI movie maker](https://kleooai.com/ai-movie-maker/): one paragraph to a finished film
- [WhatsApp chat to video](https://kleooai.com/whatsapp-chat-to-video/): your group chat as a film
- [AI video, pay as you go](https://kleooai.com/pay-as-you-go-ai-video-generator/): what each clip costs
- [Image to video](https://kleooai.com/image-to-video-ai/)

This repository holds only the documentation. The server is hosted by Kleo AI: you connect to it, there is nothing to run.

Questions: [kleooai.com/faq](https://kleooai.com/faq/)
