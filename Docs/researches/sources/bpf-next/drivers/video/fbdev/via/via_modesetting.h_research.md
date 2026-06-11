# Research: sources/bpf-next/drivers/video/fbdev/via/via_modesetting.h

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_modesetting.h`
Purpose: declarations for the basic modesetting layer. Important symbols: `VIA_PITCH_SIZE`, `VIA_PITCH_MAX`, `struct via_display_timing`, and prototypes for timing/address/pitch/depth setters. Dependencies/integration: included by higher-level setmode and helper headers. Risks/study notes: `VIA_PITCH_MAX` is later enforced in `viafbdev.c` validation.
