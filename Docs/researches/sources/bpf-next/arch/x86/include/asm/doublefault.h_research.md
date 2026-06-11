# Research: sources/bpf-next/arch/x86/include/asm/doublefault.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/doublefault.h`
- Purpose: double-fault support declarations.
- Important symbols: `doublefault_init_cpu_tss()` on 32-bit, `doublefault_shim()`.
- Dependencies/integration: hooks into early TSS/IDT setup and exception entry.
- Risks/study notes: 64-bit has no init helper here because its handling differs; `doublefault_shim` is marked `__noreturn`.
