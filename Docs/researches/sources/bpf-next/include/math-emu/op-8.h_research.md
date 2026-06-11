# Research: sources/bpf-next/include/math-emu/op-8.h

Source group: `group-003825-38f827e063e7`
Grouped report: `Docs/researches/groups/group-003825-38f827e063e7_research.md`

## `sources/bpf-next/include/math-emu/op-8.h`
- Purpose: minimal eight-word fraction support used mainly as a temporary/intermediate representation for wider operations.
- Important symbols/config:
  Storage/access macros `_FP_FRAC_DECL_8`, `_FP_FRAC_HIGH_8`, `_FP_FRAC_LOW_8`, `_FP_FRAC_WORD_8`.
  Shift-left, shift-right, and sticky right-shift helpers for eight limbs.
- Dependencies: generic soft-float word/index types (`_FP_W_TYPE`, `_FP_I_TYPE`, `_FP_W_TYPE_SIZE`).
- Integration role: backing store for large intermediate products, especially from `op-4.h` multiplication paths.
- Risks:
  The file intentionally provides only a subset of operations; consumers must not assume full arithmetic support exists here.
  Correct sticky-bit propagation across eight limbs is essential for rounding correctness upstream.
- Study notes: this is an infrastructural helper, not a complete backend. Its comment explicitly says it exists mostly to give `op-4.h` what it needs.
