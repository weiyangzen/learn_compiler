# Research: sources/bpf-next/arch/arm/mach-orion5x/orion5x.h

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/orion5x.h`
Purpose: master SoC address map, register-base macros, device/revision IDs, and IRQ inclusion for Orion5x. Integration role: foundational header consumed everywhere in this subtree for physical/virtual addresses and revision checks. Risks/study: any offset error propagates widely into MMIO code.
