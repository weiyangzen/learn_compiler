# Research: sources/bpf-next/drivers/video/fbdev/via/via_modesetting.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_modesetting.c`
Purpose: raw register programming for primary/secondary display timing, framebuffer base address, pitch, and color depth. Important symbols: `via_set_primary_timing()`, `via_set_secondary_timing()`, address setters, pitch setters, and color-depth setters. Dependencies/integration: called by LCD and general setmode code after timing selection; built on `struct via_display_timing` and direct indexed register writes. Risks/study notes: primary and secondary paths use different hardware encodings and alignment rules; comments note that some behavior is inferred from old code rather than spec (`via_set_primary_pitch()` shift).
