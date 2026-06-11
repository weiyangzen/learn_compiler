# Research: sources/bpf-next/drivers/video/fbdev/via/via_aux_vt1621.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_aux_vt1621.c`
Purpose: detect VIA VT1621 TV encoders. Important symbols: reads register `0x1B` expecting `0x02` at address `0x20`. Dependencies/integration: aux probe module only. Risks/study notes: single fixed address and single-byte signature.
