# Research: sources/bpf-next/include/linux/irqchip/arm-gic.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/arm-gic.h`
Purpose: register/bit definitions and shared helper declarations for classic ARM GIC/vGICv2-style controllers. Important symbols: CPU/distributor/hypervisor register offsets, control bits, virtual interface LR/VMCR masks, and APIs like `gic_of_init()`, `gic_send_sgi()`, `gic_migrate_target()`. Dependencies: irqdomain and ARM device-tree integration when not in assembly. Risks/study notes: this is older-generation hardware support compared with GICv3/v5; mixing similarly named macros across generations would be an easy source of mistakes.
