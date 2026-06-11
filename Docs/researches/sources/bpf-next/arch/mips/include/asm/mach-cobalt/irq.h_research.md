# Research: sources/bpf-next/arch/mips/include/asm/mach-cobalt/irq.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-cobalt/irq.h`
Purpose: Cobalt IRQ layout spanning i8259, CPU interrupt lines, GT641xx cascade, serial, ethernet, and SCSI. It defines base offsets and includes `irq_gt641xx.h`, integrating board wiring with the Linux IRQ namespace. Risks/study: CPU IRQ numbers overlap device-function meaning by board type (`RAQ2_SCSI_IRQ` vs `ETH0_IRQ`), so machine model matters.
