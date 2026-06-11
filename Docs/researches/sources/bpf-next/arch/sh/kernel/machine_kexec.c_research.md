# Research: sources/bpf-next/arch/sh/kernel/machine_kexec.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/machine_kexec.c`
- Purpose: SH kexec/crashkernel support; normal path rewrites the page list to virtual addresses, copies `relocate_new_kernel` into the control page, flushes caches, reloads VBR from BIOS, and jumps into the relocation stub.
- Integration: pairs with `relocate_kernel.S`; `reserve_crashkernel()` parses/reserves crashkernel memory and can disable `memory_limit` when the crash region overlaps it. Risk/study: `native_machine_crash_shutdown()` is explicitly a no-op for UP and “definitely broken for SMP”.
