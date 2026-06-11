# Research: sources/bpf-next/arch/x86/include/asm/crash.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/crash.h`
- Purpose: x86 crashkernel/kexec crash declarations.
- Important symbols: `crash_load_segments()`, `crash_setup_memmap_entries()`, `crash_smp_send_stop()`.
- Dependencies/integration: used by kexec/kdump code and boot-param population for second kernel.
- Risks/study notes: declaration-only.
