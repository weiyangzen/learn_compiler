# Research: sources/bpf-next/drivers/accessibility/speakup/speakup_dtlk.h

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/speakup_dtlk.h`
- Purpose: DoubleTalk/LiteTalk device protocol definitions plus returned settings layout.
- Important symbols: status bits `TTS_READABLE`, `TTS_WRITABLE`, `TTS_ALMOST_FULL`, etc.; `struct synth_settings`.
- Dependencies: included by `speakup_dtlk.c` and `speakup_ltlk.c`.
- Integration role: shared hardware contract for DoubleTalk-family drivers.
- Risks: `struct synth_settings` is filled manually from device bytes, so field interpretation must stay aligned with firmware behavior.
- Study notes: `has_indexing` exists in the struct but the probe path shown does not populate it explicitly.
