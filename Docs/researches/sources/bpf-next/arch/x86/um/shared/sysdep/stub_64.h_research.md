# Research: sources/bpf-next/arch/x86/um/shared/sysdep/stub_64.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/shared/sysdep/stub_64.h`
Purpose: 64-bit counterpart for stub syscalls and state restoration. Important symbols: `stub_syscall0..6`, `trap_myself()`, `get_stub_data()`, `stub_start()`, `stub_seccomp_restore_state()`. Dependencies: `syscall` ABI, `ARCH_SET_FS/GS`, generated offsets. Integration role: direct host syscall execution from stubs and deferred FS/GS base restoration. Risks/study notes: clobber lists and manual `r10/r8/r9` setup are ABI-critical.
