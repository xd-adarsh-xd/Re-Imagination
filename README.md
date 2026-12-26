# Re-Imagination

Makes your AI agent deliver much higher quality outputs across apps, websites, UI/UX, coding, games, SVG art, 3D, motion graphics, video editing, writing, documents, slides, data and a lot more. Works with both smaller models and larger frontier models.

You type one normal sentence. Your agent does the thinking, the building and the checking that usually takes you ten more messages.

## What it does

- **Asks what the thing really is.** Before any design, it settles what a person pictures and expects when they hear your request.
- **Stops everything from looking the same.** Look, colours and shapes are drawn at random from a large set, so two apps don't come out as twins.
- **Works on every part by itself.** Each part goes through depth, overhaul and polish, not just the first screen.
- **Builds in parallel.** In Claude Code, the parts of an app, page or game get a helper each, and your agent decides what goes in.
- **Gets judged strictly.** A fresh session of the same model, which didn't make the work, decides if it's good enough. The better version always stays.
- **Walks through the whole app.** Every screen, the menus, typing with the keyboard open, a full list and an empty one.

## Install

You need Python 3.8 or newer. For anything people look at you also need Node and Playwright, so the agent can see its own work: `npm i -g playwright && npx playwright install chromium`.

```bash
git clone https://github.com/xd-adarsh-xd/Re-Imagination.git
cd Re-Imagination
python3 -m zipfile -e Re-Imagination.zip .
cd ../your-project
python3 ../Re-Imagination/re-imagination/install.py claude
```

Change the path to where you cloned it, and `claude` to your tool:

| Your tool | The word |
|---|---|
| Claude Code | `claude` |
| Cursor | `cursor` |
| Codex | `codex` |
| Gemini CLI | `gemini` |
| OpenCode | `opencode` |
| Cline, Roo, Aider, anything that reads `AGENTS.md` | `generic` |
| Not sure | `auto` |

`--dry-run` shows what would change. `--user` installs it for all your projects. `--uninstall` takes it out again. Your own settings stay.

**Only a chat, no tools?** Paste `LITE.md` into it.
**A model on your own computer (Ollama, LM Studio, llama.cpp)?** `python3 ../Re-Imagination/re-imagination/scripts/ri.py local "what you want made"`

## Start

Open a new session in the project and type what you want, for example "Create an app for looking after my houseplants". Long and messy is fine. You do not have to mention the skill.

If the agent ignores it, say: "Open SKILL.md of the re-imagination skill and follow it."

## Good to know

It works long and hard on purpose. A full app can take more than an hour and cost several dollars in tokens, even on a small model. A one-line fix stays a one-line fix.

The reviewer and the helpers run on your own account. If you reach your usage limit too fast, set `RI_HELPERS=4` to allow four helpers at a time, or `RI_SWARM=off` to turn them off.

## Tell us how it went

Fill in `FEEDBACK.md` and open an issue with it. The most useful thing you can do: give the same request twice, once with the skill and once in an empty folder without it. Please leave out anything private.

## What is inside

Everything is packed in `Re-Imagination.zip`. The second and third line of the install unpack it.

`SKILL.md` is the skill, the same for every model. `LITE.md` is one page for a plain chat with no tools. `scripts/ri.py` is the program that leads and checks. `data/always.md` holds the rules that are in front of the agent at every step. `why/` tells how great work came about, `flow/` has a page for each step, `references/` and `data/` are for looking things up. `ETHOS.md` says why it is built this way, `SOURCES.md` names the open projects and works it owes something to.

It keeps its notes for a job in a folder called `.reimagine` in your project: the decisions, every verdict of the reviewer, the best version of each part. Delete it when you are done. It sends nothing about you or your work to us. It does fetch icons, colour sets, fonts, photos and public pages from the web.

## Licence

Free to use, also for paid work. What you make with it is yours. Not free to copy, change and share as your own. The exact words are in `LICENSE`.
