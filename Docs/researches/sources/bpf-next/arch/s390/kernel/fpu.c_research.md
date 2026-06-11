# Research: sources/bpf-next/arch/s390/kernel/fpu.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/fpu.c`
- Saves/restores kernel and task FPU/vector state with mask-based partial ranges, handling both legacy FP-only and vector-facility CPUs.
- Key functions are `__kernel_fpu_begin()`, `__kernel_fpu_end()`, `load_fpu_state()`, and `save_fpu_state()`; dependencies are `asm/fpu.h` helpers like `fpu_vstm/vlm` and CPU feature tests. Study note: mask semantics are subtle and optimized to touch only the register subsets actually in use.
