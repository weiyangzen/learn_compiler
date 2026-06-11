# Research: sources/bpf-next/include/sound/sh_dac_audio.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/sh_dac_audio.h`
- Purpose: platform-data contract for the SH DAC audio platform device.
- Important symbols/config: `struct dac_audio_pdata` exposes `buffer_size`, `channel`, and board-provided `start()` / `stop()` callbacks.
- Dependencies/integration/risk: classic board-file style integration rather than DT/ACPI discovery. Risk is that platform data is fixed and non-self-describing, so callers must match driver expectations exactly.
