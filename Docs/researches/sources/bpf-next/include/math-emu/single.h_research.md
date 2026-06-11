# Research: sources/bpf-next/include/math-emu/single.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/math-emu/single.h`
Purpose: IEEE single-precision specialization for the shared soft-fp machinery. Important symbols: `_FP_FRACBITS_S`, `_FP_EXPBITS_S`, `_FP_EXPBIAS_S`, `_FP_UNION_S`, and operation wrappers `FP_*_S`. Dependencies: requires `_FP_W_TYPE_SIZE >= 32`, target-selected multiply/divide meat, endian definitions, and the common macros from `soft-fp.h`/`op-common.h`. Risks/study notes: the union bitfield layout is ABI-facing and packed; rounding/exception behavior lives elsewhere, so this file is mostly a format contract rather than executable logic.
