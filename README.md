# Alibi Arena ⚖️

The AI accuses you of something absurd; you plead an alibi in words or doodle your evidence and caption it. Judge Marigold scores creativity, plausibility and drama, explains the ruling, offers a rival alibi to beat, and hears one appeal per five-round game.

- Pure browser app (single `index.html`, no build step, no backend of its own, no personal data collected).
- Pollinations is the only backend: text generation via `https://gen.pollinations.ai/v1/chat/completions` (model `openai/gpt-5.4-mini`).
- Users connect with **Pollinations Pay** (`<polli-connect budget="2" expiry="7" models="text">` drop-in): requests are paid from the user's own Pollinations balance, quest credit works, users set their own budget/expiry and can disconnect any time. No API key is embedded in this repo.
- A free demo mode (shuffled, non-repeating examples) lets anyone see how it works before connecting.

Built for the Pollinations quest “A game the AI judges: words or doodles (#23939)”.

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)
