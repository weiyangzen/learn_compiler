# Research: sources/bpf-next/sound/isa/adlib.c

Source group: `group-004228-4f055c1a2d08`
Grouped report: `Docs/researches/groups/group-004228-4f055c1a2d08_research.md`

## `sources/bpf-next/sound/isa/adlib.c`
Purpose: minimal ISA driver for standalone AdLib FM cards exposing only OPL3/FM functionality.

- Important symbols: `snd_adlib_match()` requires an explicit I/O port; `snd_adlib_probe()` reserves a 4-byte region, creates an `snd_opl3`, adds hwdep access, and registers the card.
- Configuration surface: only `index`, `id`, `enable`, `port`.
- Dependencies: ALSA core plus `sound/opl3.h`; there is no PCM, mixer, IRQ, or DMA handling.
- Integration role: pure FM synthesizer endpoint for cards that are just OPL/AdLib-compatible hardware.
- Risks: probe stores the reserved resource in `card->private_data`, which is unusual but acceptable here because there is no richer card-private state. No explicit detection beyond `snd_opl3_create()`.
- Study notes: `OPL3_HW_AUTO` with `integrated=1` is used, reflecting a very small driver surface compared with codec-based ISA cards.
