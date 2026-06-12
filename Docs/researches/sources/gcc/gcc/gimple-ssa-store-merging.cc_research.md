# Research: sources/gcc/gcc/gimple-ssa-store-merging.cc

## Purpose

This file implements two related GIMPLE SSA optimization passes:

- `pass_optimize_bswap`, which recognizes hand-written byte-swap and endian-load idioms and replaces them with canonical loads, rotates, or `__builtin_bswap{32,64}` forms.
- `pass_store_merging`, which scans sequences of memory stores, groups compatible stores targeting contiguous or overlapping byte/bit regions, and rewrites them into fewer wider stores when legality and profitability checks succeed.

The store-merging pass is explicitly designed for constants, string fragments, loads copied from memory, bitwise combinations of loaded values, and bit-field updates. The opening file comment lays out the three-phase algorithm: collect candidate stores into per-base chains, coalesce them into `merged_store_group`s, then emit widened replacement stores while respecting endianness, alignment, aliasing, and exception-region constraints.

## Important APIs And Data Structures

### Bswap recognition state

- `struct symbolic_number`
  Tracks a symbolic byte-origin pattern for an expression. `n` encodes where each output byte came from; `base_addr`, `offset`, `bytepos`, `src`, `alias_set`, and `vuse` describe the backing memory when the source is a load; `range` and `n_ops` bound width and approximate cost.
- `find_bswap_or_nop_load`, `find_bswap_or_nop_1`, `find_bswap_or_nop_2`
  Recursively walk GIMPLE defs and build a `symbolic_number` for load, rotate, xor/or/add, constructor, or vector-pack patterns.
- `find_bswap_or_nop_finalize`
  Computes the comparison masks used to decide whether the symbolic pattern is identity (`cmpnop`) or byte-swapped (`cmpxchg`).
- `find_bswap_or_nop`
  Main matcher used both by the standalone bswap pass and by store merging when a sequence of narrow stores may encode a byte swap.
- `bswap_replace`
  Central rewrite helper. It inserts loads, conversions, rotates, builtin calls, masks, and replacement assignments, and updates VUSE/VDEF placement carefully.

### Store-merging representation

- `class store_operand_info`
  Describes one operand used to compute a stored value. It can represent a constant, a load (`base_addr`, `bitsize`, `bitpos`, `stmt`), or an SSA value. It also records sub-bit-field region bounds and whether the operand is logically inverted.
- `class store_immediate_info`
  Per-store record produced during collection. It captures destination bit size/position, bit-region bounds, original statement, program order, RHS classification (`INTEGER_CST`, `STRING_CST`, `MEM_REF`, `BIT_*_EXPR`, `BIT_INSERT_EXPR`, `LROTATE_EXPR`, `NOP_EXPR`), optional bswap metadata (`n`, `ins_stmt`), landing-pad id, and up to two source operands.
- `class merged_store_group`
  Coalesced representation for one output region. It tracks byte/bit bounds, alignment for stores and candidate loads, original statement range, flags such as `bit_insertion`, `string_concatenation`, `only_constants`, `consecutive`, plus `val` and `mask` byte buffers used to synthesize the final merged value.
- `class imm_store_chain_info`
  Per-base-address chain of `store_immediate_info` objects. It owns the collected stores and the `merged_store_group`s derived from them, and drives coalescing plus emission.
- `hash_map<tree_operand_hash, imm_store_chain_info *> m_stores`
  Active store chains keyed by canonicalized base address inside `pass_store_merging`.
- `imm_store_chain_info *m_stores_head`
  A doubly-linked list over `m_stores` entries that provides deterministic processing order independent of hash-table iteration.

### Low-level encoding and splitting helpers

- `encode_tree_to_bitpos`
  Encodes constants or empty constructors into the merged byte buffer, including sub-byte placement and endianness-sensitive shifting/masking.
- `clear_bit_region`, `clear_bit_region_be`
  Clear target bit ranges in little-endian and big-endian byte buffers.
- `split_group`
  Chooses how a merged region is emitted as one or more stores based on alignment, masked padding, reuse of original stores, load alignment, and profitability heuristics.
- `invert_op`
  Chooses whether a merged operand/result inversion should be emitted as no-op, `BIT_NOT_EXPR`, or xor-with-mask.

## Control Flow

### `pass_optimize_bswap::execute`

1. Check gate conditions: expensive optimizations enabled, optimizing, and `BITS_PER_UNIT == 8`.
2. Discover whether `__builtin_bswap32`/`__builtin_bswap64` are available on the target and cache their argument types.
3. Build dominator info.
4. Reverse-scan each basic block so larger byte-swap idioms are rewritten before smaller overlapping idioms.
5. For each supported assignment shape (`LROTATE_EXPR`, `RROTATE_EXPR`, `BIT_IOR_EXPR`, `BIT_XOR_EXPR`, `PLUS_EXPR`, vector constructor forms), call `find_bswap_or_nop`.
6. If the symbolic pattern is legal and supported, call `bswap_replace` to rewrite the statement to a canonical load or bswap form.
7. Emit statistics counters and return `TODO_update_ssa` if any rewrite occurred.

### `pass_store_merging::execute`

1. Gate requires `flag_store_merging`, byte-sized chars/units, and consistent byte/word endianness.
2. If non-call exceptions are relevant, unsplit EH edges first so cross-block chain formation is simpler.
3. Build dominator info.
4. Iterate basic blocks and classify each with `get_status_for_store_merging`.
   - `BB_INVALID`: no useful store activity.
   - `BB_VALID`: a local block with at least two candidate stores or one eligible vector-constructor pattern.
   - `BB_EXTENDED_VALID`: the pass may keep chains open into the fallthrough successor when EH shape allows it.
5. While scanning statements:
   - Volatile non-clobber accesses terminate all open chains.
   - Vector constructors may be optimized early through `maybe_optimize_vector_constructor`, which reuses the bswap matcher.
   - Candidate stores go to `process_store`.
   - Other memory-touching statements call `terminate_all_aliasing_chains`.
6. At basic-block boundaries, either keep chains open across the fallthrough edge (`BB_EXTENDED_VALID`) or flush all chains with `terminate_and_process_all_chains`.
7. If EH-enabled CFGs changed, return `TODO_cleanup_cfg`; otherwise return `0`.

### `process_store`

This is the first phase of store merging.

1. Canonicalize the store destination with `mem_valid_for_store_merging`, deriving fixed bit size, destination bit position, enclosing bit region, and base address.
2. Classify the RHS:
   - direct constant or string;
   - direct load via `handled_load`;
   - bitwise op over one or two mergeable loads/constants;
   - bswap/nop pattern via `find_bswap_or_nop_1`;
   - fallback bit-field insertion (`BIT_INSERT_EXPR`) for sub-byte or non-byte-aligned stores.
3. Reject unsupported or non-constant-size stores and terminate aliasing chains conservatively.
4. Append the resulting `store_immediate_info` to an existing chain keyed by `base_addr`, or start a new chain.
5. After recording, terminate any other chains that alias this statement.
6. Enforce global limits with `param_max_stores_to_merge`, `param_max_store_chains_to_track`, and `param_max_stores_to_track`, flushing oldest chains when needed.

### Coalescing and emission

`imm_store_chain_info::terminate_and_process_chain` runs the remaining two phases:

1. `coalesce_immediate_stores`
   - Sort stores by destination bit position.
   - Seed a `merged_store_group`.
   - Extend the group with compatible contiguous stores, compatible overlapping constant stores, or special bswap-encodable runs via `try_coalesce_bswap`.
   - Use `check_no_overlap`, `compatible_load_p`, `stmts_may_clobber_ref_p`, landing-pad matching, and max-size checks to reject unsafe merges.
   - Materialize merged constant/mask buffers with `merged_store_group::apply_stores`.
2. `output_merged_stores`
   - For each successful group, call `output_merged_store`.
   - `output_merged_store` chooses split granularity with `split_group`, emits replacement loads/bitwise ops/stores (or a single bswap-based store), updates EH/VDEF/VUSE state, and inserts the new sequence next to the chosen original statement.
   - If emission succeeds, original non-clobber stores are removed; clobbers are intentionally preserved.

## Dependencies

This file sits deep in GCC’s middle end and depends on several subsystems:

- GIMPLE/SSA infrastructure: `gimple.h`, `ssa.h`, `gimple-iterator.h`, `gimple-fold.h`, `gimplify.h`, `gimplify-me.h`
- Tree IR and constant folding: `tree.h`, `fold-const.h`, `stor-layout.h`, `expr.h`, `optabs-tree.h`
- Alias and memory-reference analysis: `alias.h`, `tree-hash-traits.h`
- CFG, dominance, and EH handling: `cfganal.h`, `cfgcleanup.h`, `tree-cfg.h`, `except.h`, `tree-eh.h`
- Target hooks and machine constraints: `backend.h`, `target.h`, `rtl.h`
- Pass framework and diagnostics/statistics: `tree-pass.h`, `timevar.h`, `dbgcnt.h`, `gimple-pretty-print.h`, `print-tree.h`
- Selftest support: `selftest.h`

It also depends heavily on target properties and params rather than local policy alone:

- `STRICT_ALIGNMENT`
- `TARGET_SLOW_UNALIGNED_ACCESS` behavior, indirectly through alignment decisions
- builtin availability for `BUILT_IN_BSWAP32` and `BUILT_IN_BSWAP64`
- parameters such as `param_store_merging_max_size`, `param_store_merging_allow_unaligned`, `param_max_stores_to_merge`, `param_max_store_chains_to_track`, and `param_max_stores_to_track`

## Integration Points

- Pass factory exports:
  - `make_pass_optimize_bswap`
  - `make_pass_store_merging`
- The bswap matcher is shared across both passes. Store merging does not duplicate byte-swap recognition; it reuses `find_bswap_or_nop_*`, `find_bswap_or_nop_finalize`, and `bswap_replace`.
- Rewrites are integrated with SSA and memory SSA:
  - `gimple_set_vuse`, `gimple_set_vdef`
  - `unlink_stmt_vdef`, `release_defs`, `update_stmt`
  - `TODO_update_ssa` or `TODO_cleanup_cfg` on pass exit
- CFG/EH integration:
  - `unsplit_eh_edges`
  - `lookup_stmt_eh_lp`, `remove_stmt_from_eh_lp`
  - insertion of PHI args when emitting along EH edges inside `output_merged_store`
- Alias metadata is preserved when constructing widened loads/stores through `get_alias_type_for_stmts`, `reference_alias_ptr_type`, and MR dependence clique/base copying.
- Debugging and observability:
  - `dump_file` / `TDF_DETAILS` emit detailed tracing
  - `statistics_counter_event` records counts for detected nop/bswap idioms
  - `dbg_cnt (store_merging)` can throttle actual store-merging rewrites

## Risks

- Alias and memory-order correctness is the dominant risk. The file is careful, but the optimization relies on many conservative checks (`terminate_all_aliasing_chains`, `compatible_load_p`, `stmts_may_clobber_ref_p`, overlap-order checks). Any bug here would silently miscompile memory transformations.
- Endianness handling is subtle. Both symbolic-number matching and byte-buffer assembly/splitting have separate little-endian and big-endian paths, and the pass is explicitly disabled for PDP-endian or non-8-bit-byte configurations.
- Cross-block rewriting under EH is fragile. The pass can keep chains open across specific fallthrough edges and may return `TODO_cleanup_cfg` after changes. Incorrect VUSE/VDEF relocation or EH landing-pad handling would be high impact.
- Profitability is heuristic, not purely semantic. `split_group` compares original/new statement counts, can reuse original stores, and skips transformations that do not reduce useful work. That means behavior can vary with seemingly small IR differences.
- Load sinking for merged memory-copy/bitwise cases depends on dominance and bounded alias checking (`MAX_STORE_ALIAS_CHECKS`). The bound avoids compile-time blowups but forces conservative bailout in complex regions.
- Bit-field and sub-byte handling relies on custom bit-buffer manipulation. `encode_tree_to_bitpos`, `clear_bit_region`, `clear_bit_region_be`, and inversion masking are mechanically dense and easy places for off-by-one or endianness-specific mistakes.

## Test/Build Signals

- The file contains local selftests under `#if CHECKING_P`:
  - `verify_shift_bytes_in_array_left`
  - `verify_shift_bytes_in_array_right`
  - `verify_clear_bit_region`
  - `verify_clear_bit_region_be`
  - exported through `store_merging_cc_tests()`
- These selftests only cover low-level byte-array helpers. They do not cover the higher-risk pass behavior such as alias-based chain termination, bswap pattern matching, EH-aware emission, or profitability heuristics.
- Runtime signals during compiler execution include:
  - dump output when `dump_file` and `TDF_DETAILS` are enabled
  - `statistics_counter_event` for bswap/nop matches
  - `dbg_cnt (store_merging)` gating of actual merged-store emission
- Build assumptions are explicit in the pass gates:
  - `CHAR_BIT == 8`
  - `BITS_PER_UNIT == 8`
  - `BYTES_BIG_ENDIAN == WORDS_BIG_ENDIAN` for store merging
  - optimization flags and target builtin support for bswap transforms

Overall, this file is a combined legality-and-canonicalization engine for memory-store reshaping in GCC’s GIMPLE middle end. The core engineering theme is aggressive optimization under strict conservatism: every profitable rewrite path is paired with alias, dominance, alignment, EH, and target-capability checks intended to fail closed rather than risk incorrect code generation.
