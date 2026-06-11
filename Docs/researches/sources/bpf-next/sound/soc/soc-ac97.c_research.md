# Research: sources/bpf-next/sound/soc/soc-ac97.c

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/soc-ac97.c`
Purpose: ASoC-side AC’97 device lifecycle, reset wiring, and optional GPIO exposure. Important pieces are `snd_soc_alloc_ac97_component()`, `snd_soc_new_ac97_component()`, `snd_soc_free_ac97_component()`, the optional `CONFIG_GPIOLIB` GPIO chip backed by AC97 registers, and `snd_soc_set_ac97_ops[_of_reset]()` which installs bus ops and generic reset callbacks using pinctrl/GPIO state from firmware. Dependencies include AC97 core, device model, GPIO, pinctrl, and component register I/O; risk/study note: `soc_ac97_ops` and `snd_ac97_rst_cfg` are global singleton state, so only one reset configuration/bus-op owner can be active at a time.
