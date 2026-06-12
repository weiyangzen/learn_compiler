# Research: sources/gcc/gcc/config/riscv/riscv-string.cc

## Purpose
This file implements RISC-V backend expansion for string and block-memory builtins. It converts GCC middle-end string operations into target-specific RTL sequences for `strcmp`/`strncmp`, `strlen`/`rawmemchr`, `memcmp`, `memcpy`/`memmove`, and block clear. The file is organized around two execution strategies:

- Scalar expansion using Zbb or T-Head bit-manipulation instructions.
- Vector expansion using RVV when the target, tuning flags, and size/alignment heuristics allow it.

The file is therefore a policy and codegen layer: it decides whether an operation can be inlined, picks scalar versus vector lowering, emits RTL for the fast path, and falls back by returning `false` when normal GCC expansion or libc calls are preferable.

## Important APIs And Data Structures
- Helper emitter macros generate mode-polymorphic wrappers such as `do_add3`, `do_bswap2`, `do_ctz2`, `do_orcb2`, and `do_zero_extendqi2`. These abstract over `SImode` versus `DImode` instruction patterns and keep later code concise.
- `do_load` and `do_load_from_addr` centralize zero-extending loads and memory-attribute propagation for byte/halfword/word accesses.
- Public scalar/vector entry points exported from the file:
  - `riscv_expand_strcmp`
  - `riscv_expand_strlen`
  - `riscv_expand_block_compare`
  - `riscv_expand_block_move`
  - `riscv_expand_block_clear`
- Vector namespace `riscv_vector` contains:
  - `struct stringop_info { rtx avl; bool need_loop; machine_mode vmode; }`
  - `use_vector_stringop_p`, which decides whether a vectorized stringop is profitable/legal and records the chosen mode and AVL policy.
  - Vector expanders for block move, `rawmemchr`/`strlen`, `strcmp`, `setmem`, and `cmpmem`.
- Major tuning/configuration inputs used throughout:
  - `stringop_strategy`
  - `riscv_strcmp_inline_limit`
  - `riscv_memcpy_size_threshold`
  - `riscv_memmove_size_threshold`
  - `riscv_memset_size_threshold`
  - target feature flags such as `TARGET_VECTOR`, `TARGET_ZBB`, `TARGET_XTHEADBB`, `TARGET_ZICBOZ`, and `TARGET_ZIC64B`

## Control Flow
`riscv_expand_strcmp` is the clearest top-level dispatcher. It first validates inline limits, const-ness, and alignment, then prefers RVV through `riscv_vector::expand_strcmp` when vector strategy is enabled, and otherwise tries scalar lowering through `riscv_expand_strcmp_scalar`. The scalar path builds a structured RTL CFG with labels for equality, mismatch-without-NUL, mismatch-or-NUL, and final exit. It emits chunked loads, uses `orc.b` or T-Head equivalents to detect zero bytes, computes mismatch position with `ctz`/`clz`-based syndrome logic, and for full `strcmp` can hand off the unconsumed tail to libc `strcmp`.

`riscv_expand_strlen` has a similar strategy split. The vector side reuses `expand_rawmemchr` with `strlen=true`, doing first-fault vector loads, mask comparisons, `vfirst`-style first-match extraction, and pointer arithmetic to recover the resulting length. The scalar side loops over aligned XLEN-sized words, tests for zero bytes using `orc.b` or `th.tstnbz`, then counts the position of the first zero byte to compute the final length.

`riscv_expand_block_compare` delegates to a scalar memcmp expander. That expander insists on constant size, little-endian mode, Zbb availability, sufficient alignment, and a bounded byte count. It compares chunk by chunk, branches to a mismatch label on inequality, and then computes a normalized `-1` or `1` result by byte-swapping the mismatching words and comparing them in big-endian byte order.

`riscv_expand_block_move` first attempts RVV block move when vector strategy is active, otherwise falls back to scalar copy generation. Scalar copy uses either:
- Straight-line load/store expansion in `riscv_block_move_straight`, or
- A counted loop in `riscv_block_move_loop` for larger aligned copies.

The vector block move path uses `use_vector_stringop_p` to select a mode and decide between one-shot transfer versus looped transfer. It emits `vsetvli`, predicated vector loads/stores, and pointer/count updates when looping.

`riscv_expand_block_clear` is specialized: it only lowers to inline code when `Zicboz` and `Zic64b` are both enabled and the clear is large/aligned enough for 64-byte `cbo.zero` chunks. Remaining tail bytes are cleared via `clear_by_pieces`.

The latter half of the file is essentially a vector toolkit. `use_vector_stringop_p` encapsulates the legality/profitability logic for memcpy/setmem-like operations, while `check_vectorise_memory_operation` separately handles fixed-size vector memcmp suitability. These helpers prevent vector expanders from duplicating policy checks.

## Dependencies
- GCC backend RTL infrastructure: `rtx`, `rtx_insn`, `machine_mode`, `emit_insn`, `emit_jump_insn`, `gen_label_rtx`, `adjust_address`, `change_address`, `copy_addr_to_reg`, `force_reg`, `gen_rtx_*`, `emit_library_call_value`.
- RISC-V backend-generated patterns and helpers: `gen_*` instruction patterns, `riscv_emit_move`, `riscv_vector::*` helpers, LMUL/VLEN configuration, and target feature macros.
- Generic middle-end helpers: `move_by_pieces`, `clear_by_pieces`, `builtin_decl_explicit`, and optimization predicates such as `optimize_function_for_size_p`.
- The implementation assumes little-endian operation in several paths and explicitly rejects big-endian for `strcmp`/`memcmp` style expansions.

## Integration Points
- Called from RISC-V machine description expanders (`riscv.md`) for string builtins and block operations.
- Participates in instruction selection by emitting target RTL directly rather than returning abstract tree-level transformations.
- Interacts with libc fallback for the tail of scalar `strcmp` when only an initial inline prefix is compared.
- Uses backend tuning knobs and target feature bits, so the same source emits very different code depending on ISA string, vector configuration, and optimization mode.

## Risks
- The file is highly feature-gated; wrong target-flag plumbing can silently disable an optimized path and change code generation behavior.
- Many fast paths require constant sizes, minimum alignment, little-endian mode, or specific ISA subsets. Missing one precondition changes control flow from inline expansion to fallback.
- Scalar `strcmp` and `memcmp` depend on subtle byte-order transformations, syndrome construction, and branchless result synthesis. Off-by-one errors here would be correctness bugs, not just missed optimizations.
- Vector paths rely on correct AVL, LMUL, mask, and predication handling. Mismatches between assumed and actual vector-mode properties would surface as miscompiles.
- Some interfaces return `false` instead of diagnosing unsupported cases. That is correct for GCC expansion hooks, but it means behavior shifts indirectly to other expanders or libc lowering and can be hard to trace.

## Test/Build Signals
- The file contains many `gcc_assert` and `gcc_unreachable` checks, which act as internal invariants during compiler bootstrap/testing.
- Several comments explicitly reference testsuite-covered behavior, such as the `strncmp(..., 0)` case not being inlined.
- Build-time success depends on generated instruction patterns like `gen_zero_extendsidi2`, `gen_pred_store`, `gen_read_vl`, and bit-manipulation patterns being available for the configured backend.
- Heuristic guardrails are visible in code: size thresholds, `IMM_REACH` limits, `MOVE_RATIO`, alignment checks, and `optimize_function_for_size_p` early exits all signal when GCC intentionally refuses inline expansion.
