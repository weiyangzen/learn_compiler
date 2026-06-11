# Research: sources/bpf-next/arch/mips/include/asm/mach-ip30/kernel-entry-init.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip30/kernel-entry-init.h`
Purpose: minimal IP30 early-boot hooks. `kernel_entry_setup` is empty and `smp_slave_setup` only loads `gp` from `a0`, integrating head.S with a simple SMP bootstrap ABI. Risks/study: the SMP entry contract is encoded only by that register move.
