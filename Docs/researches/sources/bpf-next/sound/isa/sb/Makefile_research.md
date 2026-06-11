# Research: sources/bpf-next/sound/isa/sb/Makefile

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/sb/Makefile`
- Purpose: Kbuild manifest for ISA Sound Blaster-family ALSA components.
- Important configuration: object aggregates for `snd-sb-common`, `snd-sb8-dsp`, `snd-sb16-dsp`, `snd-sb16-csp`, `snd-sb8`, `snd-sb16`, `snd-sbawe`, `snd-emu8000-synth`, `snd-jazz16`; conditional addition of `snd-sb16-csp.o`.
- Integration role: expresses how EMU8000, Jazz16, and SB common pieces are packaged into modules.
- Dependencies: EMU8000 functionality is split between the card driver (`snd-sbawe`) and sequencer plugin (`snd-emu8000-synth`).
- Risks: CSP object inclusion depends on `CONFIG_SND_SB16_CSP=y`, which changes the linked contents of `snd-sb16` and `snd-sbawe`.
- Study notes: use this to understand why several EMU8000 source files are not standalone modules.
