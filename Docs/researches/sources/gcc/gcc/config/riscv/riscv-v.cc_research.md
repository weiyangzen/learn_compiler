# Research: sources/gcc/gcc/config/riscv/riscv-v.cc

## Purpose

`riscv-v.cc` is the main implementation file for GCC's RISC-V Vector (`V`) backend helpers. It centralizes RTL expansion support for RVV instruction emission, vector constant synthesis, vector-length (`vl`) handling, mode selection, broadcast/gather/decompress helpers, and a large set of predicates that other RISC-V backend code uses to recognize profitable or legal RVV forms.

The file is not a single pass or single feature; it acts as a shared support layer between machine description patterns, backend expansion code, and later RVV-specific optimization passes such as AVL propagation and `vsetvl` insertion/scheduling.

## Important APIs and data structures

### `imm_avl_p (machine_mode mode)`

Determines whether a mode's element count can be encoded as an immediate AVL for `vsetivli`. It handles tuple modes by dividing total units by `NF`, since segmented operations interpret AVL per register rather than across the whole tuple.

### `insn_expander<MAX_OPERANDS>`

This local template class is the core instruction-construction utility in the file.

Key responsibilities:
- Validates flag combinations such as `HAS_MASK_P`, `HAS_MERGE_P`, tail/mask policy flags, operand-arity flags, and rounding mode flags.
- Builds operand arrays with `create_output_operand` and `create_input_operand`.
- Synthesizes implicit operands such as:
  - all-ones masks
  - one-true masks
  - `RVV_VUNDEF` merge operands
  - tail and mask policy operands
  - AVL type operands
  - floating-point or fixed-point rounding-mode operands
- Computes whether the emission is VLMAX/VLS/NONVLMAX and chooses the `vl` operand accordingly.
- Calls `expand_insn` under `temporary_volatile_ok` when any operand is memory.

This abstraction underpins:
- `emit_vlmax_insn`
- `emit_vlmax_insn_lra`
- `emit_nonvlmax_insn`
- `emit_avltype_insn`

### `rvv_builder` implementation methods

The class is declared in `riscv-v.h`, but many of its pattern-analysis methods are implemented here. Important methods include:
- `can_duplicate_repeating_sequence_p`
- `is_repeating_sequence`
- `repeating_sequence_use_merge_profitable_p`
- `combine_sequence_use_slideup_profitable_p`
- `combine_sequence_use_merge_profitable_p`
- `get_merged_repeating_sequence`
- `get_merge_scalar_mask`
- `single_step_npatterns_p`
- `npatterns_vid_diff_repeated_p`
- `interleaved_stepped_npatterns_p`
- `npatterns_all_equal_p`

These methods classify constant vector layouts so expansion can choose among broadcasts, merge chains, gather, `vid`, shifts, multiplies, and slide operations.

### Mode and policy helpers

Exported helpers implemented here include:
- `get_mask_mode (machine_mode)`
- `get_lmul_mode (scalar_mode, int)`
- `get_m1_mode (machine_mode, bool)`
- `get_vector_mode (scalar_mode, poly_uint64)`
- `get_tuple_mode (...)`
- `get_prefer_tail_policy ()`
- `get_prefer_mask_policy ()`
- `get_avl_type_rtx (...)`

These provide canonical RVV machine-mode selection and policy defaults used across the backend.

### Constant/vector legality helpers

Notable predicates:
- `valid_vec_immediate_p`
- `const_vec_all_same_in_range_p`
- `const_vec_all_in_range_p`
- `can_be_broadcast_p`
- `strided_broadcast_p`
- `gather_scatter_valid_offset_p`
- `whole_reg_move_p`
- `whole_reg_loadstore_p`
- `splat_to_scalar_move_p`

These functions encode backend legality and profitability rules that shape whether expansion uses scalar moves, memory-backed broadcasts, gather/scatter, or whole-register moves.

## Control flow

### 1. RVV instruction emission

The first major control path is operand assembly plus instruction emission:
1. Callers provide an `icode`, `insn_flags`, and logical operands.
2. `insn_expander::emit_insn` derives the vector type mode from operand 0 or 1 based on flags.
3. It appends destination, mask, merge, arithmetic operands, `vl`, tail/mask policy, AVL type, and rounding mode operands.
4. It verifies the final operand count against `insn_data[(int) icode].n_operands`.
5. It emits the insn through `expand_insn`.

This lets higher-level helpers emit VLMAX and non-VLMAX instructions without duplicating operand protocol logic.

### 2. Vector-constant construction

The second large control path is constant vector synthesis:
1. `expand_const_vector` classifies the source constant.
2. Duplicate vectors go through `expand_const_vec_duplicate`.
3. Series vectors go through `expand_const_vec_series` / `expand_vec_series`.
4. Variable-length encoded constants build an `rvv_builder`, `quick_push` the pattern elements, and `finalize`.
5. The builder classification selects one of:
   - repeating duplicate expansion
   - one-step expansion
   - stepped/interleaved stepped expansion
6. Subroutines then synthesize the result with broadcasts, `vid`, scalar arithmetic, merge masks, slide operations, gather, and partial-lane overwrite sequences.

This is a major integration point with GCC's constant-vector lowering because many middle-end constants must be materialized in legal RVV form.

### 3. Broadcast and gather/decompress lowering

Helpers such as `expand_broadcast`, `expand_set_first`, `emit_vlmax_gather_insn`, `emit_vlmax_masked_gather_mu_insn`, and `emit_vlmax_decompress_insn` select between scalar, vector-vector, vector-scalar, masked, and memory-backed broadcast/gather forms based on element shape and operand legality.

### 4. Backend query/predicate support

The later parts of the file provide many small query helpers that inspect recognized RTL instructions, attributes, and modes:
- `vlmax_avl_type_p`
- `nonvlmax_avl_type_p`
- `has_vl_op`
- `tail_agnostic_p`
- `get_sew (rtx_insn *)`
- `get_vlmul (rtx_insn *)`
- `count_regno_occurrences`

These are consumed by later RVV-specific passes and post-expansion transforms.

## Dependencies

Direct dependencies visible in the file include:
- GCC backend core headers: `rtl.h`, `emit-rtl.h`, `recog.h`, `expr.h`, `optabs.h`, `insn-config.h`, `insn-attr.h`, `tm-constrs.h`
- RISC-V backend support: `riscv-v.h`, target macros such as `TARGET_VECTOR`, `TARGET_ZVFH`, `TARGET_XTHEADVECTOR`, `TARGET_MIN_VLEN`
- RTL/vector infrastructure: `rtx-vector-builder.h`
- Machine description generated interfaces such as `code_for_pred_*`, `gen_vsetvl`, `gen_vlmax_avl`, and `insn_data`

Internal dependencies inside the file are heavy. Many helpers are layered:
- emission helpers depend on `insn_expander`
- constant-vector expansion depends on `rvv_builder`
- legality predicates feed broadcast/gather choice points
- mode-selection helpers feed both the builder constructor and expansion routines

## Integration points

- `riscv-v.h` exposes selected APIs from this file, especially `rvv_builder`, `get_mask_mode`, `get_vector_mode`, and `valid_vec_immediate_p`.
- `riscv.cc` references `valid_vec_immediate_p` and constructs `rvv_builder`.
- `riscv-avlprop.cc` references `imm_avl_p`.
- Machine descriptions in `autovec.md` and `vector.md` call `riscv_vector::get_vector_mode` and `get_mask_mode`.
- `TARGET_VECTORIZE_GET_MASK_MODE` is implemented in `riscv.cc` by delegating to `riscv_vector::get_mask_mode` for vector modes.
- Late RVV passes rely on predicates such as `vlmax_avl_type_p`, `has_vl_op`, and policy helpers to reason about inserted vector instructions.

In practice, this file is a hub between RVV RTL generation, mode legality, and later optimization/cleanup.

## Risks

- The file is extremely broad. Changes in one helper can affect expansion, legality, and post-RA behavior far away from the edit site.
- `insn_expander` depends on precise flag discipline. Invalid flag combinations or operand ordering bugs can silently misencode RTL until a later internal error or recognizer failure.
- Several paths branch on `can_create_pseudo_p ()` or `lra_in_progress`, so pre-RA and post-RA behavior diverge intentionally. Regressions can appear only late in compilation.
- Constant-vector expansion uses heuristics rather than purely semantic selection. Profitability decisions in merge/slide/gather lowering can regress code quality without breaking correctness.
- Some helpers assume encoded RVV invariants, such as power-of-two `npatterns` or mode availability through `get_vector_mode (...).require ()`. Unsupported combinations tend to end in assertions or `gcc_unreachable ()`.
- Tuple-mode handling in `imm_avl_p` and mask-mode derivation is subtle; mistakes can produce incorrect AVL or mask widths for segmented operations.

## Test/build signals

- The file is compiled as `riscv-v.o` and included in the RISC-V backend object list (`config.gcc` references `riscv-v.o`).
- Cross-file references show it is part of active backend plumbing rather than dead code:
  - `riscv.cc` calls into `valid_vec_immediate_p` and `rvv_builder`
  - `riscv-avlprop.cc` uses `imm_avl_p`
  - `autovec.md`, `vector.md`, and `riscv-string.cc` use `get_vector_mode` / `get_mask_mode`
- ChangeLog entries indicate frequent maintenance across 2023-2024 for builder classification, mask mode handling, and immediate-vector legality, which is a signal that this area is actively tuned and regression-prone.
- Useful validation signals after edits would be:
  - successful rebuild of GCC's RISC-V backend objects
  - RVV-focused `dg` tests covering vector constants, broadcasts, gather/scatter, AVL propagation, and tuple modes
  - no new `gcc_assert` / `gcc_unreachable` failures in pre-RA or LRA code paths
