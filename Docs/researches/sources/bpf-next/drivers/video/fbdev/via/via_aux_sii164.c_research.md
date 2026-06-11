# Research: sources/bpf-next/drivers/video/fbdev/via/via_aux_sii164.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_aux_sii164.c`
Purpose: detect Silicon Image SiI164 PanelLink transmitters across an address range. Important symbols: reads 4-byte ID `{0x01,0x00,0x06,0x00}` from `0x00`; scans `0x38..0x3F`. Dependencies/integration: another aux probe module plugged into `via_aux_probe()`. Risks/study notes: straightforward signature match; no runtime behavior beyond registration.
