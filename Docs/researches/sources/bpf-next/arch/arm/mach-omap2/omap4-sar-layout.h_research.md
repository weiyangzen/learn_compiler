# Research: sources/bpf-next/arch/arm/mach-omap2/omap4-sar-layout.h

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap4-sar-layout.h`
- Purpose: symbolic layout of SAR RAM save areas for OMAP4/5.
- Important symbols: bank offsets, SCU/L2 save slots, CPU wakeup NS address offsets, wakeupgen backup regions, backup-status bit.
- Integration role: shared ABI between low-level PM code, wakeupgen save/restore, and resume firmware/ROM expectations.
- Risks/study notes: wrong offset usage would corrupt resume state; note distinct OMAP4 vs OMAP5 wakeupgen save offsets.
