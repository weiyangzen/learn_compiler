# Research: sources/bpf-next/include/math-emu/op-1.h

Source group: `group-003825-38f827e063e7`
Grouped report: `Docs/researches/groups/group-003825-38f827e063e7_research.md`

## `sources/bpf-next/include/math-emu/op-1.h`
- Purpose: one-word fraction primitives for the soft-float engine.
- Important symbols/config:
  Fraction declaration/access macros like `_FP_FRAC_DECL_1`, `_FP_FRAC_SET_1`, `_FP_FRAC_HIGH_1`.
  Shift/add/sub/compare helpers including sticky right shift `_FP_FRAC_SRS_1`.
  Raw pack/unpack macros `_FP_UNPACK_RAW_1*` and `_FP_PACK_RAW_1*`.
  Arithmetic kernels: `_FP_MUL_MEAT_1_*`, `_FP_DIV_MEAT_1_*`, `_FP_SQRT_MEAT_1`.
  Int conversion and cross-width conversion helpers.
- Dependencies: requires generic FP state fields (`X##_f`, `X##_e`, `X##_s`), host-word typedefs, `_FP_WFRACBITS_*`, `_FP_WORK_*`, `udiv_qrnnd`, and union types from format headers.
- Integration role: provides the low-level operations used when a floating format’s fraction fits in a single machine word.
- Risks:
  Macro arguments may be evaluated in subtle ways; callers must obey expected lvalue conventions.
  Division/multiplication variants assume availability of specific machine primitives or compiler behavior.
  Sticky-bit handling is correctness-critical for rounding.
- Study notes: this is the simplest execution backend. The raw unpack/pack macros expose the convention used across the emulator: split native values into sign/exponent/fraction fields, do canonical math elsewhere, then repack.
