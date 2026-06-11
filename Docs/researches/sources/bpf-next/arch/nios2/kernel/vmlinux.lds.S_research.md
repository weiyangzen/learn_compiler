# Research: sources/bpf-next/arch/nios2/kernel/vmlinux.lds.S

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/kernel/vmlinux.lds.S`
Purpose: linker script for Nios II kernel image layout. Important details are start address `CONFIG_NIOS2_MEM_BASE | CONFIG_NIOS2_KERNEL_REGION_BASE`, section ordering, GOT placement, exception table alignment, init/percpu/data/BSS layout, and `ENTRY(_start)`. Integration role: boot/runtime memory map contract with `head.S`; risk: section placement assumptions feed relocation, cache, and exception-vector copying logic.
