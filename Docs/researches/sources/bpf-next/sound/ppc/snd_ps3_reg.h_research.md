# Research: sources/bpf-next/sound/ppc/snd_ps3_reg.h

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/ppc/snd_ps3_reg.h`
- Purpose: exhaustive register offsets, field masks, and bit semantics for the PS3 audio block.
- Important symbols: MMIO offsets for interrupt/config, DMAC, 3-wire output, and SPDIF registers; `PS3_AUDIO_KICK_*` state/event fields; FIFO destination macros like `PS3_AUDIO_AO_3W_LDATA()`.
- Dependencies: consumed exclusively by `snd_ps3.c` in this subset.
- Integration role: hardware ABI description for the PS3 driver; almost every MMIO access in `snd_ps3.c` is expressed through these macros.
- Risks: this file is dense and low-level; field polarity and write semantics vary (`RWIVF` style annotations), so misuse can break DMA or output routing silently.
- Study notes: the long comments are valuable because driver logic in `snd_ps3.c` closely follows these state machines, especially `KICK` status/event handling and audio-port interrupt behavior.
