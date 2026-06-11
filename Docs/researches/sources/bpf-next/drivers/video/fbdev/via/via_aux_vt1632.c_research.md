# Research: sources/bpf-next/drivers/video/fbdev/via/via_aux_vt1632.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_aux_vt1632.c`
Purpose: detect VIA VT1632 DVI transmitters. Important symbols: reads 4-byte ID `{0x06,0x11,0x92,0x31}` and scans addresses `0x08..0x0F`. Dependencies/integration: aux probe module only. Risks/study notes: broad scan range suggests board variance; no functional control path shown here.
