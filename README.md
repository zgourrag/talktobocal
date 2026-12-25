# Bocal Safe

Turn a frustrated draft into a calm paragraph you can post in the Bocal channel. Built for 1337 Coding School students.

You can try it live at **https://zakaryae.me/talktobocal/**.

Bocal Safe keeps your facts and your request, addresses the Bocal as a team, and removes wording that targets a person. It runs entirely in your browser: no API, no backend, no external requests.

## Features

- **Edits in place.** It rewrites your own sentences instead of swapping in a template.
- **Collective framing.** `@handles`, titled names, some named targets and "he/she" become "the Bocal".
- **Removes hostile wording.** Insults, threats, sarcasm and some motive assumptions are dropped or reframed.
- **Risk indicator.** `Clear`, `Review Mentions` or `Personal Target Detected`, describing what was found in your draft.
- **What changed.** A list of the edits, so you can check each one.
- **Three tones.** Constructive, Direct & Neutral, Formal.
- **Languages.** English, French and a small set of common Darija / Franco-Arabic words.
- **Names to hide.** Add any name the rules might miss.
- Live word and character count, one-click copy, saved draft, Reset, and `Cmd/Ctrl + Enter`.

## Usage

1. Open [zakaryae.me/talktobocal](https://zakaryae.me/talktobocal/) (or `index.html` locally in a browser). There is nothing to install or build.
2. Write your draft on the left.
3. Add people's names under **Names to hide**, separated by commas.
4. Open **Edits & risk** and review the changes.
5. Read the result, then copy it.

## Host it on GitHub Pages

1. Push `index.html` and this README to a repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
4. Your app will be at `https://<your-username>.github.io/<repo-name>/`.

## How it works

The rewriter is plain JavaScript using regular expressions and word lists:

1. Maps slang and Darija words to English or French.
2. Replaces mentions, names and direct address with the Bocal.
3. Calms repeated punctuation and all-caps phrases.
4. Splits sentences into clauses and removes or reframes only the hostile parts.
5. Joins the result into one paragraph and adds a greeting and closing, except in the Direct & Neutral tone.

## Dev check

Open the page with `#test` at the end of the address (reload if it was already open), then look at the browser console. Each case logs `PASS` or `FAIL`.

The cases cover empty input, multiple mentions, cluster IDs, times and error codes, insults, threats and listed names.

## Limitations

- It is rule-based and does not understand context. It can miss insults, names and sarcasm, or change a word it should have kept.
- Darija support covers only a few words. Others stay as written.
- French handling is more limited than English.
- It cannot guarantee that a message follows school rules or that you won't be sanctioned. **Always read it before posting.**

## Privacy

Your draft and hidden names are saved in your browser's `localStorage`. On a shared computer, click **Reset** when you're done.

## Contributing

Issues and pull requests are welcome, especially new Darija words and examples the rewriter gets wrong. Remove real names and personal details from examples first.
