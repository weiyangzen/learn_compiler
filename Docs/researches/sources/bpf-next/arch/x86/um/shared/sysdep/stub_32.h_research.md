# Research: sources/bpf-next/arch/x86/um/shared/sysdep/stub_32.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/shared/sysdep/stub_32.h`
Purpose: 32-bit inline-asm syscall/trap helpers and stub utility routines. Important symbols: `stub_syscall0..6`, `trap_myself()`, `get_stub_data()`, `stub_start()`, `stub_seccomp_restore_state()`, `STUB_MMAP_NR`, `MMAP_OFFSET`. Dependencies: `int $0x80`, generated offsets, `struct stub_data_arch`. Integration role: executes host syscalls directly from stub context and restores deferred TLS updates. Risks/study notes: `stub_syscall6()` must juggle `%ebp`; `get_stub_data()` derives page-local shared storage via PC-relative trickery.
