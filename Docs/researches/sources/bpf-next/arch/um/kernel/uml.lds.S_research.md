# Research: sources/bpf-next/arch/um/kernel/uml.lds.S

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/uml.lds.S`
Purpose: UML static linker script defining section layout, executable start, embedded syscall-stub region, init/data/bss placement, and exported ELF linker symbols. Important symbols: `__binary_start`, `_text`, `__syscall_stub_start/end`, `__init_begin/end`, `_edata`, `__bss_start`, `_end`. Dependencies: x86/UML linker macros from `asm/vmlinux.lds.h` and `asm/common.lds.S`. Integration role: controls final memory image shape, including the dedicated `.syscall_stub` section used by userspace stub mapping. Risks/study notes: section placement is ABI-critical for `stub_start`, `__binary_start`, and syscall-stub address calculations.
