# Research: sources/bpf-next/arch/arm/mach-omap1/board-ams-delta.h

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/board-ams-delta.h`
Purpose: board-local GPIO numbering for AMS Delta. Important symbols: pin numbers for keyboard data/clock, modem IRQ, hook switch, smartcard pins, config, and NAND ready/busy. Integration role: shared numbering contract between board code and FIQ logic. Risks/study notes: definitions exist only under `CONFIG_MACH_AMS_DELTA`, so code using them is configuration-coupled.
