# Research: sources/bpf-next/arch/arm/mach-orion5x/common.h

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/common.h`
Purpose: exported Orion5x constants, helper prototypes, optional DT-board hooks, PCI interfaces, and simple register bit-set/clear macros. Integration role: umbrella header for board files and common subsystems. Risks/study: `orion5x_setbits/clrbits` are explicitly not preempt-safe.
