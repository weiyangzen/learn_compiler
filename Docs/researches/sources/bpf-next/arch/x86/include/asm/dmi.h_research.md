# Research: sources/bpf-next/arch/x86/include/asm/dmi.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/dmi.h`
- Purpose: x86 DMI early-memory allocation/remap helpers.
- Important symbols: `dmi_alloc()`, `dmi_early_remap/unmap`, `dmi_remap/unmap`.
- Dependencies/integration: uses `extend_brk()` and early memory mapping APIs; DMI is initialized very early.
- Risks/study notes: `dmi_alloc()` is `__init` and uses early boot allocator semantics only.
