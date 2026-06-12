# Research: sources/gcc/gcc/config/nds32/nds32-memory-manipulation.cc

## Purpose
This file implements NDS32-specific expansion helpers for bulk memory operations: `cpymem`, `setmem`, `strlen`, and multi-register load/store construction. It chooses between loop-based and unrolled strategies, exploits NDS32 load-multiple/store-multiple instructions where profitable, and handles special alignment restrictions such as the v3m unaligned-access limitation.

## Important APIs/Data Structures
- Low-level emit helpers:
  - `nds32_emit_load_store`
  - `nds32_emit_post_inc_load_store`
  - `nds32_emit_mem_move`
  - `nds32_emit_mem_move_block`
- Copy expansion:
  - `nds32_expand_cpymemsi_loop_unknown_size`
  - `nds32_expand_cpymemsi_loop_known_size`
  - `nds32_expand_cpymemsi_loop`
  - `nds32_expand_cpymemsi_unroll`
  - `nds32_expand_cpymemsi`
- Set/memset preparation helpers:
  - `nds32_gen_dup_4_byte_to_word_value_aux`
  - `nds32_gen_dup_4_byte_to_word_value`
  - `nds32_gen_dup_8_byte_to_double_word_value`
  - `emit_setmem_doubleword_loop`
  - `emit_setmem_byte_loop`
  - `nds32_expand_setmem_loop`
  - `nds32_expand_setmem_loop_v3m`
  - `nds32_expand_setmem_unroll`
  - `nds32_expand_setmem`
- String scan:
  - `nds32_expand_strlen`
- Multiple-transfer builders:
  - `nds32_expand_load_multiple`
  - `nds32_expand_store_multiple`

## Control Flow
- `nds32_expand_cpymemsi` is the top-level copy entry point.
  - It first attempts `nds32_expand_cpymemsi_unroll`, which is limited to constant-size, non-volatile, bounded-size copies and uses repeated load-multiple/store-multiple blocks plus scalar cleanup.
  - If unrolling is not suitable and optimization is aggressive (`!optimize_size && optimize > 2`), it falls back to a loop strategy.
  - The loop path selects known-size or unknown-size handling based on whether the byte count is constant.
- Known-size copy expansion has three main cases:
  - fewer than 8 bytes: byte loop only;
  - exact multiple of 8: repeated double-word block moves;
  - otherwise: delegate to the unknown-size loop, which handles an aligned block-copy phase plus byte tail.
- `nds32_expand_setmem` is the top-level memset entry point.
  - It only expands at `-O3`-class optimization levels.
  - On v3m with insufficient alignment, it uses `nds32_expand_setmem_loop_v3m`, which byte-aligns the destination first because v3m cannot safely use unaligned word transfers.
  - Otherwise it prefers an unrolled fill when the size is a small constant, and falls back to the generic loop form.
- Value replication for memset builds 32-bit or 64-bit repeated-byte patterns either with DSP instructions or with generic shift/OR sequences.
- `nds32_expand_strlen` emits a word-at-a-time loop using a load-multiple style access and the NDS32 `ffb` instruction to find the target byte, then computes the final length as pointer subtraction.
- `nds32_expand_load_multiple` and `nds32_expand_store_multiple` build `PARALLEL` RTL patterns describing register blocks plus optional base-register update, with a single-element fast path using unaligned load/store patterns.

## Dependencies
- GCC RTL construction and expansion: `emit_move_insn`, `emit_insn`, `expand_binop`, `emit_cmp_and_jump_insns`, `gen_label_rtx`, `gen_rtx_MEM`, `gen_rtx_REG`, `gen_rtx_PARALLEL`, `adjust_address`, `adjust_automodify_address_nv`, `copy_to_mode_reg`, `force_reg`.
- Generic optabs such as `and_optab`, `add_optab`, `sub_optab`, `ashl_optab`, and `ior_optab`.
- NDS32 helpers declared elsewhere, especially `nds32_expand_load_multiple`, `nds32_expand_store_multiple`, and `nds32_di_*_part_subreg`.
- Target feature/config macros: `TARGET_ISA_V3M`, `TARGET_REDUCED_REGS`, `NDS32_EXT_DSP_P`, `UNITS_PER_WORD`, and optimization flags.
- Generated MD patterns such as `gen_unaligned_store_update_base_dw`, `gen_unspec_ffb`, `gen_unaligned_load_update_base_w`, `gen_unaligned_load_w`, and `gen_unaligned_store_w`.

## Integration Points
- This file serves as the backend implementation behind NDS32 `cpymem`, `setmem`, `strlen`, and multiple-transfer machine-description patterns.
- The emitted `PARALLEL` forms from `nds32_expand_load_multiple` and `nds32_expand_store_multiple` are designed to match dedicated NDS32 MD patterns for `lmw/smw`-style instructions.
- The optimization gating means generic GCC expansion can still handle these operations when NDS32-specific expansion declines, so this file acts as a profitability-aware fast path rather than the only implementation.
- Alignment-sensitive paths integrate target ISA constraints directly into expansion decisions, especially for v3m.

## Risks
- Copy and fill profitability thresholds are hard-coded and architecture-specific; they can become stale if register pressure, scheduler behavior, or instruction costs change.
- Several algorithms rely on non-volatile memory and constant-size assumptions. If those guards drift from actual MD semantics, code motion or incorrect instruction selection could occur.
- v3m alignment handling is subtle: some paths reject unaligned bulk operations, while others realign first. Any missed edge case risks trap-prone accesses.
- The value-replication helpers mix DSP-specific and generic sequences; maintaining equivalent semantics across both paths is important for correctness.
- `strlen` uses word-at-a-time scanning and target-specific `ffb` behavior, so off-by-one or target-byte interpretation bugs could miscompute lengths.

## Test/Build Signals
- The file contains many `gcc_assert` checks on mode and memory invariants, which should catch internal misuse during compiler testing.
- Expansion decisions depend on `optimize`, `optimize_size`, target ISA flags, and register-set configuration, so coverage needs multiple optimization and `-m` option combinations.
- Because the file emits structured RTL rather than raw asm strings for most operations, many breakages should appear as pattern-matching or combine failures during backend testing.
- There are no local tests here. Useful validation signals are generated assembly for `memcpy`/`memset`/`strlen`, execution tests across alignment cases, and regression coverage for reduced-register and v3m targets.
