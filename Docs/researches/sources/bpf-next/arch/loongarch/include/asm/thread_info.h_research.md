# Research: sources/bpf-next/arch/loongarch/include/asm/thread_info.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/thread_info.h`
- Purpose/keys: defines low-level `thread_info`, thread stack geometry (`THREAD_SIZE 16K`), current-thread pointer registers (`$tp`, `$sp`), and LoongArch-specific TIF bits for FPU/SIMD/LBT/32-bit modes/singlestep.
- Deps/role: directly consumed by entry asm and scheduler/preemption logic.
- Risks/notes: comments stress cacheline fit and shared-stack placement; field order is assembly-coupled.
