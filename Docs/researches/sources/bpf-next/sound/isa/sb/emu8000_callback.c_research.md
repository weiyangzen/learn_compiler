# Research: sources/bpf-next/sound/isa/sb/emu8000_callback.c

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/sb/emu8000_callback.c`
- Purpose: EMU8000 backend implementation for the generic `snd_emux` synthesizer engine.
- Important symbols: operator table `emu8000_ops`, voice allocator `get_voice()`, lifecycle hooks `start_voice()`, `trigger_voice()`, `release_voice()`, `terminate_voice()`, realtime updates (`set_pitch`, `set_volume`, etc.), GS sysex handling, and optional OSS ioctl bridge.
- Dependencies: generic EMUX voice/sample infrastructure, low-level EMU8000 register writers from [`emu8000.c`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/sb/emu8000.c), MIDI controller constants.
- Integration role: translates sequencer voice events and soundfont parameters into concrete EMU8000 channel programming.
- Risks: voice stealing is heuristic and can cut active notes; state decisions mix software voice state with live register reads (`CVCF`, `CCCA`), so desync could mis-prioritize channels. The FX loader skips a fixed 16-byte header without validating file structure beyond type/mode dispatch.
- Study notes: this is the runtime note engine; sample storage and raw hardware init are elsewhere.
