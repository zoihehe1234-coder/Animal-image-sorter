# Animal Image Sorter (AI Agent + MCP)

Upload an image and an AI agent sorts it into **Pets**, **Birds**, **Ocean_Animals** or **Other**, using a custom-trained model exposed as an MCP tool.

## Tech stack
- PyTorch (MobileNetV3 Small)
- FastAPI and Cloudflare quick tunnel
- n8n (AI Agent, MCP Server and MCP Client)
- Google Gemini

## Flow
Upload form → `/upload` → AI Agent → MCP tool `classify_image` → result

| MCP tool | What it does |
|---|---|
| `classify_image` | Runs the trained model and saves the image in its category folder |
| `get_stats` | Counts images in each folder |

Predictions under 70% confidence are filed under **Other**.

## How to run
1. Open the notebook in Google Colab, select a T4 GPU and run all cells.
2. Import the workflow JSON into n8n.
3. Paste the printed tunnel URLs into `Upload Image`, `classify_image` and `get_stats`.
4. Set the MCP Client endpoint to `https://YOUR_N8N_DOMAIN/mcp/animal-tools`.
5. Select your Gemini credential, publish, and open the form URL.

## Notes
The tunnel URL changes when it is restarted. The API has no authentication, so it is meant for demos only.
