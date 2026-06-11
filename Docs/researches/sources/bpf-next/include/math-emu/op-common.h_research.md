# Research: sources/bpf-next/include/math-emu/op-common.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/math-emu/op-common.h`
Purpose: central macro layer for soft-float canonicalization, arithmetic, comparison, sqrt, and int conversions. Important symbols: `_FP_UNPACK_CANONICAL`, `_FP_PACK_CANONICAL`, `_FP_ADD_INTERNAL`, `_FP_MUL`, `_FP_DIV`, `_FP_SQRT`, `_FP_TO_INT`, `_FP_FROM_INT`, and helper `__FP_CLZ`. Dependencies: heavily parameterized by format/word-count macros from `soft-fp.h` plus target meat hooks like `_FP_MUL_MEAT_*`, `_FP_DIV_MEAT_*`, `_FP_SQRT_MEAT_*`, exception/rounding policy, and fraction primitives from `op-{1,2,4,8}.h`. Risks/study notes: all behavior is macro-expanded and mutates temporary operands in place, so debugging control flow, signed-zero rules, denormal handling, overflow/underflow exceptions, and NaN propagation requires tracing the exact format-specific expansion.
