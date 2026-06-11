# Research: sources/bpf-next/drivers/video/fbdev/via/via_aux_ch7301.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_aux_ch7301.c`
Purpose: detect Chrontel CH7301 DVI transmitters on likely I2C addresses. Important symbols: `probe()` reads register `0x4B` expecting `0x17`; `via_aux_ch7301_probe()` checks addresses `0x75` and `0x76`. Dependencies/integration: registers a named aux driver via `via_aux_add()` when detected. Risks/study notes: identification is a single-register heuristic, not a richer vendor/device-ID read.
