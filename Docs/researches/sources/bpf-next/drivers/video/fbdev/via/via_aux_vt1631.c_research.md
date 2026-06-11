# Research: sources/bpf-next/drivers/video/fbdev/via/via_aux_vt1631.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_aux_vt1631.c`
Purpose: detect VIA VT1631 LVDS transmitters. Important symbols: reads 4-byte ID `{0x06,0x11,0x91,0x31}` at address `0x38`. Dependencies/integration: aux probe module only. Risks/study notes: unlike `lcd.c`’s manual VT1631 detection path, this module only registers presence and does not expose extra behavior here.
