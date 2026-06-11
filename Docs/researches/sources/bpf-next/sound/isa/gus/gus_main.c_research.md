# Research: sources/bpf-next/sound/isa/gus/gus_main.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gus_main.c`
- Core GUS object lifecycle and board-agnostic initialization layer.
- `snd_gus_create()` allocates `struct snd_gus_card`, requests I/O/IRQ/DMA resources, initializes register pointers and locking, and registers a low-level ALSA device. `snd_gus_initialize()` then performs version/memory detection, DMA/IRQ latch setup, and GF1 start.
- Contains joystick mixer control, memory detection for plain GF1 cards, DMA/IRQ latch programming (`snd_gus_init_dma_irq()`), version classification into Classic/MAX/ACE/Extreme flags, and PM suspend/resume entry points.
- Also exports the internal symbol surface for the rest of ALSA (`snd_gf1_*`, `snd_gus_*`), making this file the library boundary for GUS board drivers.
- Risks/study notes: resource management is old-style manual ISA ownership, not devm; negative IRQ encoding is later used by some frontends; card identity flags drive many cross-file behavior branches.
