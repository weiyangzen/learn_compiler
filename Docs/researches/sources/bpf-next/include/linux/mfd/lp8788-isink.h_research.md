# Research: sources/bpf-next/include/linux/mfd/lp8788-isink.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/lp8788-isink.h`
Purpose: tiny shared definition header for LP8788 current-sink channels. Important symbols: register addresses for sink control, output-current selection, and per-channel PWM, masks for sink current fields, PWM range constants, and three static lookup arrays mapping logical sink index to current-output register/mask and PWM register. Dependencies/integration: meant for LP8788 LED/current-sink child code that wants table-driven addressing instead of conditionals. Risks/study notes: the static arrays live in the header, so every translation unit including it gets its own copy; acceptable for small const data but worth noting. Channel 1 and 2 share one current register with different masks, which the tables make explicit.
