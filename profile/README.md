<picture>
  <source media="(prefers-color-scheme: dark)" srcset="viewgum-lockup-dark.svg">
  <img src="viewgum-lockup-light.svg" alt="viewgum" height="44">
</picture>

ViewGum makes vertical short videos from a topic: script, voice, pictures, captions and sound, sized for TikTok, Instagram Reels,
YouTube Shorts and Facebook Reels. You edit them in chat or on a timeline, or from your AI assistant.

| Repository | What it is |
|---|---|
| [short-form-video-specs](https://github.com/viewgum/short-form-video-specs) | Safe zones in pixels for TikTok, Shorts and Reels, length and caption limits, PNG overlay templates, a JavaScript module and a CLI, with each figure's source and the date it was read. Free, works offline |
| [shortform-preflight](https://github.com/viewgum/shortform-preflight) | Checks a video file against the upload limits TikTok, YouTube Shorts, Instagram Reels and Facebook Reels publish, with the source for each figure: a CLI, a GitHub Action and a JavaScript module on ffprobe. Free |
| [skills](https://github.com/viewgum/skills) | Agent skills and the ViewGum MCP connector for Claude Code, Codex, Gemini CLI and other agents. Seven skills work with no account (specs, scripts, hooks, post copy, upload checks, AI labels); making videos needs a paid ViewGum plan and credits |
| [business-video-skills](https://github.com/viewgum/business-video-skills) | Short video plans for small businesses: twelve skills that turn a few lines about a business into 15 video ideas and a 30-day calendar, with 35 ad and claim rules by industry, each with its source, and a claim checker. Free, no account |
| [ffmpeg-vertical-video](https://github.com/viewgum/ffmpeg-vertical-video) | Tested FFmpeg commands for 9:16 video: 16:9 to 9:16, one export for every app's upload specs, captions inside the safe zone, compression to a size, loudness and more, each run in CI on generated clips. Also an agent skill |
| [short-form-captions](https://github.com/viewgum/short-form-captions) | Word timestamps from Whisper and other speech-to-text tools to SRT, WebVTT or ASS captions inside the safe zone, with word highlighting, and a caption checker against Netflix and BBC subtitle guidelines. A CLI, a JavaScript module and an agent skill |
| [in-this-town-story-skill](https://github.com/viewgum/in-this-town-story-skill) | An agent skill that writes In this town and In this world story scripts for vertical shorts: a rule test, the eleven beats measured on 30 transcripts, seven twist kinds, a pace and line checker and two worked scripts. Free, no account |
| [rules-horror-story-skill](https://github.com/viewgum/rules-horror-story-skill) | An agent skill that writes rules horror stories for vertical shorts: a setting with a keeper, three to five unexplained rules, the rule broken and the turn: the form measured on 71 narrations, a one-minute template, a script checker and two worked scripts. Free, no account |
| [stickman-history-video-skill](https://github.com/viewgum/stickman-history-video-skill) | An agent skill that writes stickman history videos: a test for which stories work with stick figures, every name, date and number listed with its source sentence, one action a line with a scene plan, a script checker and two worked scripts from National Park Service pages. Free, no account |
| [quiz-shorts-skill](https://github.com/viewgum/quiz-shorts-skill) | An agent skill that writes quiz and trivia shorts: one to three questions with three answers each, a timer as long as the question takes to read, a reveal with one sentence of why and a source for every answer, with a quiz checker. Free, no account |
| [small-business-video-scripts](https://github.com/viewgum/small-business-video-scripts) | Fill-in 30-second short video scripts for twelve kinds of local business, from salons to accountants, each with what to leave out, an agent skill that fills one in and a checker for the claim words each trade should back up or cut. CC BY 4.0 |
| [short-video-ideas-by-business](https://github.com/viewgum/short-video-ideas-by-business) | Short video ideas for small businesses by kind, from roofers to restaurants, as CSV and JSON, each linked to the page that says why it works. CC BY 4.0 |
| [safe-zones-extension](https://github.com/viewgum/safe-zones-extension) | A browser extension for Chrome, Edge and Firefox that shades what TikTok, Instagram Reels, YouTube Shorts and Facebook Reels cover on a vertical video or image on any page. Stores and sends nothing. MIT |
| [awesome-small-business-video](https://github.com/viewgum/awesome-small-business-video) | Official, free resources for small businesses making short vertical videos: each app's business help, music a business may use, the rules for ads, endorsements, fake reviews and AI labels, and free editing apps, each with a quote and the day it was read, and the maintainer's guides for small businesses |
| [awesome-short-form-video](https://github.com/viewgum/awesome-short-form-video) | A list of open tools and official docs for making vertical video with code, the command line or agents, every link checked |
| [short-form-script-benchmark](https://github.com/viewgum/short-form-script-benchmark) | An open method for testing how AI models write 30 to 60 second scripts for TikTok, Shorts and Reels: briefs, rubric, checks, scoring and a runner |

[viewgum.com](https://viewgum.com) · [Free tools](https://viewgum.com/tools) · [Connect an AI assistant](https://viewgum.com/agents) ·
[X](https://x.com/getviewgum)
