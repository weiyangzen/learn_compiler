# Research: sources/bpf-next/include/linux/platform_data/video-ep93xx.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/video-ep93xx.h`
Purpose: EP93xx framebuffer machine data. Key symbols: many `EP93XXFB_*` flag bits, `EP93XXFB_ENABLE` convenience mask, and `struct ep93xxfb_mach_info` with setup/teardown/blank callbacks. Integration role is driving panel signal polarity/interface mode and optional board power hooks. Risks/study: flags encode timing/polarity and memory chip-select choice, so they are hardware-register-near.
