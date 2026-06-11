# Research: sources/bpf-next/include/sound/pcm_iec958.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/pcm_iec958.h`
- Small helper API for building IEC958 consumer channel-status bytes.
- Important symbols: `snd_pcm_create_iec958_consumer_default`, runtime and hw_params-based fill/create helpers.
- Dependencies: PCM runtime/hw_params and basic integer types.
- Integration role: shared utility for S/PDIF and HDMI-like digital audio paths needing correct channel-status programming.
- Risks/study notes: this is helper-only; semantic correctness depends on caller passing buffer lengths and runtime/params matching the actual stream.
