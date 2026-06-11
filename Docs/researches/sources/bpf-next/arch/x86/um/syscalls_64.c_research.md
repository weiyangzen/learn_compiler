# Research: sources/bpf-next/arch/x86/um/syscalls_64.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/syscalls_64.c`
Purpose: 64-bit UML-specific syscall implementations for `arch_prctl` and `mmap`, plus no-op `arch_switch_to()`. Important symbols: `arch_prctl()`, `SYSCALL_DEFINE2(arch_prctl)`, `SYSCALL_DEFINE6(mmap)`. Dependencies: FS/GS base stored in UML regs, `ksys_mmap_pgoff`, page alignment. Integration role: guest-visible arch syscalls and context-switch semantics for x86_64 UML. Risks/study notes: `arch_prctl()` currently manipulates `current` registers even when passed `task`, which is enough for visible code paths here but worth studying in ptrace contexts.
