# Research: sources/bpf-next/arch/x86/um/asm/processor_32.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/asm/processor_32.h`
Purpose: 32-bit UML arch-thread definition including TLS descriptors and debug regs. Important symbols: `struct uml_tls_struct`, `struct arch_thread`, `INIT_ARCH_THREAD`, `arch_flush_thread()`, `arch_copy_thread()`, `current_sp/bp()`. Dependencies: `asm/ldt.h`, `faultinfo`, `host_has_cmov`. Integration role: per-thread state container used by ptrace/TLS/signal paths. Risks/study notes: TLS array state (`present`, `flushed`) is central to deferred host TLS synchronization.
