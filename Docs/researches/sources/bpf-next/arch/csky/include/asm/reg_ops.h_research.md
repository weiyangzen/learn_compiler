# Research: sources/bpf-next/arch/csky/include/asm/reg_ops.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/reg_ops.h`
Minimal inline assembly wrappers for control-register access via `mfcr` and `mtcr`. These macros are architectural primitives used throughout setup, MMU, SMP, PMU, and CPU-probing code. Risk is portability and compiler sensitivity: these are raw string-based asm helpers with only `"memory"` clobbers.
