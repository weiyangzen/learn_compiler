# Research: sources/bpf-next/sound/isa/sb/emu8000_synth.c

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/sb/emu8000_synth.c`
- Purpose: sequencer-device glue that instantiates the EMU8000 synth backend and optional PCM device.
- Important symbols: `snd_emu8000_probe()`, `snd_emu8000_remove()`, `emu8000_driver`.
- Dependencies: EMUX core, EMU8000 hardware state from [`emu8000.c`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/sb/emu8000.c), local helpers from [`emu8000_local.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/sb/emu8000_local.h).
- Integration role: when the sequencer device is created, it allocates `snd_emux`, attaches the EMU8000 operator table, builds the sample-memory allocator, registers MIDI/seq ports, and creates PCM device 1 if DRAM is present.
- Risks: assumes a single synth instance per `snd_emu8000`; if `memhdr` is already initialized it logs and frees it, indicating defensive handling of unexpected reentry rather than clean multi-init support.
- Study notes: this is the top of the EMU8000 synth stack; all other EMU8000 files are support layers below it.
