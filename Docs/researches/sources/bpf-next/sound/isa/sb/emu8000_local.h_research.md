# Research: sources/bpf-next/sound/isa/sb/emu8000_local.h

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/sb/emu8000_local.h`
- Purpose: local header tying the EMU8000 source set together.
- Important content: forward declarations for sample management, EMUX ops setup, and PCM emulation; includes shared EMU8000 and ALSA core headers.
- Integration role: internal contract across `emu8000_callback.c`, `emu8000_patch.c`, `emu8000_pcm.c`, and `emu8000_synth.c`.
- Dependencies: `sound/emu8000.h` and `sound/emu8000_reg.h`.
- Risks: minimal by itself; correctness depends on these declarations matching the sibling implementations.
- Study notes: use it as the index of the EMU8000 subcomponents.
