# Research: sources/bpf-next/include/sound/opl3.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/opl3.h`
- Full register/spec and software state header for Yamaha OPL2/OPL3/OPL4 FM synthesis support.
- Important symbols: large register/bit macro set, FM patch/instrument structs, `snd_opl3_voice`, `snd_opl3`, and creation/hwdep/sequencer entry points.
- Dependencies: hwdep, timer, sequencer, OSS sequencer, FM UAPI.
- Integration role: central FM synth backend for legacy cards, exposing both direct hwdep control and sequencer-driven voice allocation.
- Risks/study notes: many code paths are behind sequencer configs; voice allocation, note-off timing, and 2-op vs 4-op connection rules are complex and worth tracing in implementation.
