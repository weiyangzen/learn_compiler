# Research: sources/bpf-next/include/math-emu/quad.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/math-emu/quad.h`
Purpose: IEEE-754 quad-precision format description and wrapper API for the soft-fp core. Important symbols: format constants (`_FP_FRACBITS_Q`, `_FP_EXPBITS_Q`, `_FP_EXPBIAS_Q`, `_FP_QNANBIT_Q`, `_FP_IMPLBIT_Q`), `_FP_UNION_Q`, and public-style wrappers like `FP_UNPACK_Q`, `FP_PACK_Q`, `FP_ADD_Q`, `FP_TO_INT_Q`. Dependencies: assumes `_FP_W_TYPE_SIZE` from `sfp-machine.h`, byte order macros, and raw pack/unpack helpers for 2-word or 4-word backends. Risks/study notes: layout differs materially between 32-bit-word and 64-bit-word targets, so ABI-sensitive bitfield packing and `long double` representation compatibility are the main review points.
