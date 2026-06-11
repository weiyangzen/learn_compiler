# Research: sources/bpf-next/arch/arm/kernel/vmlinux.lds.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/kernel/vmlinux.lds.S`
Default non-XIP ARM kernel linker script. It lays out `.head.text`, `.text`, rodata, exception tables, unwind sections, init sections, percpu, TCM, RW data, and BSS with different alignments under configs like `CONFIG_STRICT_KERNEL_RWX`, `CONFIG_ARM_MPU`, `CONFIG_SMP_ON_UP`, and `CONFIG_ARM_UNWIND`; it also exports `__start_rodata_section_aligned` when strict RWX is enabled. Integration role is the canonical ARM kernel image layout; risk is similarly high around alignment, init/discard section handling, and the ordering constraints called out in the comments for unwind section discards.
