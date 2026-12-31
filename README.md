# next-action-hero

**Claude asks. You click.**

Claude Code's replies often end in a choice: "Should I push it?", "Which one: A, B or C?". next-action-hero reads the reply and puts those choices above the prompt as buttons. A click sends that choice as your prompt.

![Claude asks "Should I use Redis, Postgres or SQLite?". Three buttons appear above the prompt, and pressing the first sends "Use Redis".](demo.gif)

## Install

At the Claude Code prompt:

```
/plugin install next-action-hero --marketplace z0rd0n88/claude-mod-ity
```

Then start a new session.

## What you get

| Claude ends with | Buttons |
|---|---|
| "Should I push it?" | Yes, No |
| "Should I merge it now or wait for review?" | Merge it now, Wait for review |
| "Pick one: merge, rebase or squash." | merge, rebase, squash |
| "If you'd like, I can also add tests." | Go ahead |

When Claude offers nothing, it can show a step the turn left open in your repo, marked `⎇`: Fix the failing tests, Commit these changes or Open a pull request.

- Works in the terminal and in the Claude Desktop Code tab.
- In the terminal, type a button's number and press Enter, or press ctrl+x tab to focus the buttons.
- Finds the choices with plain pattern matching, with no model call. An optional setting, off by default, has Haiku suggest a next step when Claude offers none.
- Version 0.3.0 was used live on Claude Code 2.1.357 in the terminal. Mods use an early-access plugin API, so a Claude Code update can break one.
- English only. It guesses from wording, so read a button before you click it.

## Code and full docs

This page is the showcase. The code, settings, tests and issues live in [claude-mod-ity](https://github.com/z0rd0n88/claude-mod-ity#next-action-hero), with my other Claude Code mods.
