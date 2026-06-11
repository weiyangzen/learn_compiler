# Research: sources/bpf-next/arch/parisc/include/asm/unistd.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/unistd.h`
Purpose: kernel-side syscall helper macros and arch syscall feature selection.

Important symbols/configuration:
- Maps `__NR_Linux_syscalls` to generated `__NR_syscalls`.
- Defines inline userspace-style syscall asm helpers `syscall0`..`syscall5` via `K_INLINE_SYSCALL`.
- PIC save/restore around syscall uses `%r4` to preserve `%r19`.
- Enumerates many `__ARCH_WANT_*` feature toggles for generic syscall table selection.

Dependencies/integration:
- Depends on uapi syscall numbers and PA-RISC calling convention.

Risks/study notes:
- Register/clobber list is subtle and architecture-specific.
- Only up to 5 wrapper macros exposed here despite internal support patterns for 6 args.
