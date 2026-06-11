# Research: sources/bpf-next/sound/soc/samsung/arndale.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/arndale.c`
Purpose: Arndale board machine driver supporting either RT5631 or WM1811/WM8994-based audio cards. Key symbols: `arndale_rt5631_hw_params()`, `arndale_wm1811_hw_params()`, two DAI-link arrays/cards, `arndale_audio_probe()`, and `arndale_put_of_nodes()`. Dependencies/integration: parses `samsung,audio-cpu` and `samsung,audio-codec` phandles, binds Samsung I2S CPU DAIs to selected codec links, and registers one card chosen by `of_match`. Risks/study notes: clock programming is codec-specific and asymmetric; OF node lifetime is manually managed on both probe failure and remove.
