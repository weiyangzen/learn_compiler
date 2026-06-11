# Research: sources/bpf-next/arch/mips/include/asm/mach-ip27/kernel-entry-init.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip27/kernel-entry-init.h`
Purpose: IP27 early assembly setup, especially TLB wiring for mapped kernels and SMP slave relocation. `MAPPED_KERNEL_SETUP_TLB`, `kernel_entry_setup`, and `smp_slave_setup` depend on SN/NASID macros and kernel-directory structures, integrating boot-time address translation with NUMA node-local memory. Risks/study: this is highly platform-specific assembly and very sensitive to CONFIG_MAPPED_KERNEL.
