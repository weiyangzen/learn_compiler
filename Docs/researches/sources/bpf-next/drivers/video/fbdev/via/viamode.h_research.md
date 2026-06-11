# Research: sources/bpf-next/drivers/video/fbdev/via/viamode.h

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/viamode.h`
Purpose: declarations for mode tables and lookup helpers. Important symbols: `struct VPITTable`, `struct patch_table`, externs for chipset mode tables and counts, plus best-mode function prototypes. Dependencies/integration: included by `hw.h` and mode-selection code. Risks/study notes: extern list includes `VX800_ModeXregs[]`, but the visible implementation file only defines `VX855_ModeXregs[]`; that inconsistency is a concrete follow-up point.
