# Research: sources/bpf-next/drivers/video/fbdev/via/via_aux_vt1622.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_aux_vt1622.c`
Purpose: detect VIA VT1622 digital TV encoders. Important symbols: checks register `0x1B == 0x03` at addresses `0x20` and `0x21`. Dependencies/integration: aux probe module only. Risks/study notes: detection overlaps address space used by other VT16xx probes, so probe ordering can matter if signatures are ambiguous.
