# Research: sources/bpf-next/arch/x86/um/asm/processor.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/asm/processor.h`
Purpose: common processor/thread helpers for UML x86. Important symbols: `KSTK_EIP/ESP/EBP`, `ARCH_IS_STACKGROW`, `native_pause()`, `cpu_relax()`, `task_pt_regs()`. Dependencies: time-travel mode, `faultinfo`, per-bitness processor headers, generic processor helpers. Integration role: architecture glue for thread state access and spin-wait behavior. Risks/study notes: `cpu_relax()` is altered for time-travel modes, which is a UML-specific semantic change.
