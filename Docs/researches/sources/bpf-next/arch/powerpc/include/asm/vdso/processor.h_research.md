# Research: sources/bpf-next/arch/powerpc/include/asm/vdso/processor.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/vdso/processor.h`
Purpose: defines vDSO-safe thread-priority hint macros and `cpu_relax()` using feature fixups. Dependencies/integration: PPC64 gets real HMT/pause semantics; PPC32 falls back to `barrier()`; risk/study note: `cpu_relax()` behavior changes across POWER10 via `CPU_FTR_ARCH_31`, which matters for spin-wait tuning.
