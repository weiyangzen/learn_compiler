# Research: sources/bpf-next/include/sound/sh_fsi.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/sh_fsi.h`
- Purpose: platform-data definitions for Renesas SH FSI audio.
- Important symbols/config: flags `SH_FSI_FMT_SPDIF`, `SH_FSI_ENABLE_STREAM_MODE`, and `SH_FSI_CLK_CPG`; `struct sh_fsi_port_info` carries per-port flags and tx/rx IDs; `struct sh_fsi_platform_info` contains ports A and B.
- Dependencies/integration/risk: depends on clocks and ASoC headers and is intended for platform code supplying static hardware description. Study note: the meaning of flags is compact and hardware-specific, so board files must treat them as ABI.
