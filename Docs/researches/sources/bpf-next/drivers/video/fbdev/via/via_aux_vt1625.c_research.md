# Research: sources/bpf-next/drivers/video/fbdev/via/via_aux_vt1625.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_aux_vt1625.c`
Purpose: detect VIA VT1625 HDTV encoders. Important symbols: checks register `0x1B == 0x50` at `0x20` and `0x21`. Dependencies/integration: aux probe module only. Risks/study notes: same overlapping-address observation as other VT16xx probes.
