# Research: sources/bpf-next/sound/soc/samsung/littlemill.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/littlemill.c`
Purpose: Littlemill machine driver for Samsung I2S + WM8994 + WM1250 baseband path with jack detection and FLL management. Key symbols: `littlemill_set_bias_level[_post]()`, `littlemill_hw_params()`, `bbclk_ev()`, `littlemill_late_probe()`, and two DAI links. Dependencies/integration: relies on WM8994 FLL1/FLL2 clocking, WM1250 baseband on AIF2, and WM8994/WM8958 mic-detect helpers. Risks/study notes: global `sample_rate` drives bias-time clock decisions; bias handlers and hw_params both manipulate FLL1, so sequencing matters.
