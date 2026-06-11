# Research: sources/bpf-next/include/sound/opl4.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/opl4.h`
- Very small extension API for OPL4 devices.
- Important symbols: forward declaration of `snd_opl4` and `snd_opl4_create`.
- Dependencies: reuses `opl3.h`.
- Integration role: OPL4 creation returns both OPL3 FM and OPL4 PCM-ish objects for combined devices.
- Risks/study notes: all substantive behavior lives elsewhere; this header mostly signals layering.
