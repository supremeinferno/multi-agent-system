# Nexus

Nexus is an early multi-agent research assistant, and the first version of what became
[CODEX](https://github.com/supremeinferno/codex-neural). You give it a topic; four steps
research it and hand back a written report with a review of that report.

Live frontend: <https://nexus-ai-research.vercel.app>

## How it works

`backend/pipeline.py` runs four steps in order and returns everything they produced:

1. **Search agent:** asks for recent, reliable information about the topic.
2. **Reader agent:** picks the most relevant URL from the search results and scrapes it for detail.
3. **Writer:** turns the search results and the scraped page into a report: introduction, at least three key findings, conclusion and sources.
4. **Critic:** scores the report out of 10 and lists strengths, areas to improve and a one-line verdict.

The agents are built with LangChain (`create_agent`) and use two tools from `backend/tools.py`:
`tavily_search` (web search through Tavily) and `scrape_webpage` (requests + BeautifulSoup).

The frontend is a React + Vite app (`frontend/src/App.jsx`) that sends the topic to
`POST /api/research`, renders the report as Markdown, and can save it as a PDF.

## Project layout

```
backend/
  main.py          FastAPI app: GET /api, POST /api/research
  pipeline.py      the four steps above
  agents.py        model setup, agents, writer and critic chains
  tools.py         tavily_search and scrape_webpage
  api/index.py     entry point for Vercel's Python runtime
frontend/          React + Vite UI
```

## Running it locally

Backend (Python 3.11+):

```sh
cd backend
pip install -r requirements.txt
export TAVILY_API_KEY=...      # web search
export EXPLABS_API_KEY=...     # model endpoint configured in agents.py
uvicorn main:app --reload      # http://127.0.0.1:8000
```

The model is configured at the top of `backend/agents.py`. An earlier Gemini setup with a
Mistral fallback is still there, commented out, if you'd rather use those providers.

You can also run the pipeline without the web UI: `python pipeline.py` asks for a topic in the terminal.

Frontend:

```sh
cd frontend
npm install
npm run dev                    # talks to http://127.0.0.1:8000 by default
```

Set `VITE_API_URL` to point the frontend at a deployed backend. The backend's CORS settings
in `main.py` only allow `https://nexus-ai-research.vercel.app`, so add your own origin there
when you deploy somewhere else.

## License

[MIT](LICENSE)
