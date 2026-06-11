# Research: sources/bpf-next/arch/arm64/include/asm/stacktrace.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/stacktrace.h`
Purpose: arm64 stack classification helpers and backtrace entry point. It provides `stackinfo_get_*()`/`on_*_stack()` helpers for task, IRQ, overflow, optional SDEI, and EFI stacks, plus per-CPU stack pointers. Integration: layered above the common unwind code; risk is that correctness depends on per-CPU stack-base bookkeeping being initialized and current.
