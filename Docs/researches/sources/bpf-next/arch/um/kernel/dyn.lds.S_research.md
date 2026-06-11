# Research: sources/bpf-next/arch/um/kernel/dyn.lds.S

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/dyn.lds.S`
- Purpose: main dynamic linker script for the UML kernel image.
- Important symbols: `_start`, `__binary_start`, `.syscall_stub`, inclusion of `asm/common.lds.S`, section ordering for init/text/data/bss/debug/modinfo, and the `ASSERT` limiting syscall-stub size to one page.
- Dependencies/integration: controls all linker-visible symbols used by memory setup, init/setup iteration, exception tables, constructors, and shared stub code.
- Risks/study notes: section order is semantically important for UML’s reserved-memory model; the syscall stub page-size assertion is a real hard limit.
