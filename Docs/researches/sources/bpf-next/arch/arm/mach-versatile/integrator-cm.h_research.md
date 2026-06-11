# Research: sources/bpf-next/arch/arm/mach-versatile/integrator-cm.h

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/integrator-cm.h`
- Purpose: declarations and bit definitions for Integrator core-module control registers.
- Important symbols: `cm_get()`, `cm_control()`, `cm_init()`, `cm_clear_irqs()`, and many `CM_CTRL_*` bit macros for AP/CP modules.
- Dependencies/integration: shared by Integrator AP/CP machine files and common Integrator support.
- Risks/study notes: pure register-definition header; actual MMIO lifetime is handled in `integrator.c`.
