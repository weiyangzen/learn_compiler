# Research: sources/bpf-next/arch/riscv/kernel/vmlinux.lds.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vmlinux.lds.S`
Primary non-XIP linker script for the RISC-V kernel image. It defines text/init/data/bss/percpu layout, alternative patching sections, relocation tables, EFI-specific boundaries, and exported debug/modinfo/ELF sections.

Important layout hooks are `HEAD_TEXT_SECTION`, `INIT_TEXT`, `RO_DATA`, `RW_DATA`, `PERCPU_SECTION`, `__rela_dyn_start/end`, and `__alt_start/end`. Integration role is core binary ABI/layout. Risks are broad: any section misplacement affects boot, alternatives, relocatable kernels, or EFI images.
