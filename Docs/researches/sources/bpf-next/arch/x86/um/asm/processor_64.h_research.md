# Research: sources/bpf-next/arch/x86/um/asm/processor_64.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/asm/processor_64.h`
Purpose: 64-bit UML arch-thread definition with debug regs and faultinfo only. Important symbols: `struct arch_thread`, `INIT_ARCH_THREAD`, empty flush/copy hooks. Integration role: simpler per-thread state because x86_64 uses FS/GS base in saved register set instead of TLS descriptors. Risks/study notes: empty copy/flush is intentional; TLS semantics live elsewhere.
