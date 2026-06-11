# Research: sources/bpf-next/include/math-emu/op-2.h

Source group: `group-003825-38f827e063e7`
Grouped report: `Docs/researches/groups/group-003825-38f827e063e7_research.md`

## `sources/bpf-next/include/math-emu/op-2.h`
- Purpose: two-word fraction primitives for soft-float operations.
- Important symbols/config:
  Two-limb storage via `X##_f0`/`X##_f1`; shift helpers `_FP_FRAC_SLL_2`, `_FP_FRAC_SRL_2`, sticky shift `_FP_FRAC_SRS_2`.
  Carry/borrow helpers through `__FP_FRAC_ADDI_2`, `__FP_FRAC_ADD_2`, `__FP_FRAC_SUB_2`, `__FP_FRAC_DEC_2`.
  Raw pack/unpack macros `_FP_UNPACK_RAW_2*`, `_FP_PACK_RAW_2*`.
  Arithmetic kernels for multiplication, division, square root, integer assembly/disassembly, and width conversion.
- Dependencies: same soft-float framework as `op-1.h`, plus multiword arithmetic helpers such as `add_ssaaaa`, `sub_ddmmss`, `umul_ppmm`, `udiv_qrnnd`, and possibly GMP-like `mpn_*` hooks for alternative algorithms.
- Integration role: backend for formats whose significand spans two host words; it is the likely companion for double precision on 32-bit hosts.
- Risks:
  Performance and correctness depend on target-provided low-level arithmetic macros.
  Multiple alternative algorithms exist; choosing or defining primitives incorrectly would break normalization/carry propagation.
  Some macro bodies use statement expressions/GNU extensions.
- Study notes: compared with `op-1.h`, this file introduces explicit multi-limb carry handling and several multiplication strategies, showing where target ports can tune the emulator.
