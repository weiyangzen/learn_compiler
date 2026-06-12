# Research: sources/gcc/gcc/basic-block.h

## Purpose
`basic-block.h` defines GCC's core control-flow graph data structures and helper APIs for basic blocks and edges. It establishes the canonical in-memory representation of CFG nodes/edges for both GIMPLE and RTL forms, plus the macros and inline helpers used throughout the compiler to iterate blocks, inspect connectivity, manipulate partitions, and derive edge counts/probabilities from block profiles.

## Important APIs/Data Structures
- `class edge_def`:
  - endpoints `src` / `dest`
  - pending edge instruction union `insns`
  - pass-private `aux`
  - `goto_locus`
  - `dest_idx`
  - edge `flags`
  - `profile_probability probability`
  - inline `count()` derived from `src->count.apply_probability(probability)`
- Edge flags:
  - enum `cfg_edge_flags` via `cfg-flags.def`
  - `EDGE_ALL_FLAGS`
  - `EDGE_COMPLEX`
- `rtl_bb_info`: RTL-specific trailing insn, header, and footer state.
- `gimple_bb_info`: GIMPLE statement sequence and phi-node sequence.
- `struct basic_block_def`:
  - predecessor/successor vectors
  - pass-private `aux`
  - loop membership
  - dominator/postdominator nodes
  - linked-list neighbors `prev_bb` / `next_bb`
  - IL-dependent union carrying either GIMPLE data or RTL head/rtl info
  - flags, index, and `profile_count count`
- Block flags:
  - enum `cfg_bb_flags` via `cfg-flags.def`
  - `BB_ALL_FLAGS`
  - `BB_FLAGS_TO_PRESERVE`
  - partition helpers `BB_PARTITION`, `BB_SET_PARTITION`, `BB_COPY_PARTITION`
- Function/CFG access macros:
  - `ENTRY_BLOCK_PTR_FOR_FN`, `EXIT_BLOCK_PTR_FOR_FN`
  - `basic_block_info_for_fn`, `n_basic_blocks_for_fn`, `n_edges_for_fn`
  - `BASIC_BLOCK_FOR_FN`, `SET_BASIC_BLOCK_FOR_FN`
- Iteration macros:
  - `FOR_EACH_BB_FN`, `FOR_EACH_BB_REVERSE_FN`, `FOR_ALL_BB_FN`
  - `FOR_BB_INSNS`, `FOR_BB_INSNS_SAFE`
  - `FOR_BB_INSNS_REVERSE`, `FOR_BB_INSNS_REVERSE_SAFE`
  - `FOR_EACH_EDGE`
- Canonical block/edge helpers:
  - `ENTRY_BLOCK`, `EXIT_BLOCK`, `NUM_FIXED_BLOCKS`
  - `EDGE_CRITICAL_P`
  - `single_succ_p`, `single_pred_p`
  - `single_succ_edge`, `single_pred_edge`
  - `single_succ`, `single_pred`
  - `find_fallthru_edge`
  - `bb_has_eh_pred`, `bb_has_abnormal_pred`
  - `has_abnormal_or_eh_outgoing_edge_p`
  - `has_abnormal_call_or_eh_pred_edge_p`
- Probability/count utilities:
  - `check_probability`
  - `combine_probabilities`
  - `apply_scale`
  - `apply_probability`
  - `inverse_probability`

## Control Flow
1. Frontend or optimization code obtains CFG state for a function through the accessor macros and linked block chain.
2. Passes iterate blocks using `FOR_EACH_BB_FN` or include entry/exit with `FOR_ALL_BB_FN`.
3. For RTL blocks, instruction walks rely on `BB_HEAD`, `BB_END`, and the `FOR_BB_INSNS*` macros.
4. Edge traversal uses `edge_iterator` plus `FOR_EACH_EDGE` over predecessor or successor vectors.
5. Profile-aware consumers derive edge execution counts lazily through `edge_def::count()`, which applies the edge probability to the source block's `profile_count`.
6. Higher-level CFG transforms and analyses use the inline helpers to query structural constraints like single predecessor/successor, fallthrough edges, EH/abnormal edges, and critical-edge status.

## Dependencies
- Includes `<profile-count.h>` for `profile_count` and profile probability/count operations.
- Uses many GCC core types declared elsewhere, including:
  - `basic_block`
  - `const_basic_block`
  - `gimple_seq`
  - `rtx_insn`
  - `location_t`
  - `loop`
  - `et_node`
  - `vec<edge, va_gc>`
- Depends on `cfg-flags.def` for both edge and block flag enumerations.
- Assumes surrounding CFG/function infrastructure from headers such as `cfg.h` and `function.h`.

## Integration Points
- This is a foundational shared header across tree and RTL optimizers, profile propagation, CFG cleanup, loop analysis, and code generation.
- `backend.h` re-exports it, so many backend passes consume it transitively.
- The unioned `basic_block_def::il` makes the same CFG node abstraction serve both GIMPLE and RTL pipelines, which is central to GCC's multi-IR architecture.
- The `aux` fields on both blocks and edges are explicit extension hooks for passes to attach temporary analysis data without modifying the base structures.

## Risks
- The header is macro-heavy; misuse of iteration or access macros can lead to subtle bugs, especially when elements may be deleted during traversal.
- `edge_def::count()` is derived rather than stored, so consumers must remember that accurate block counts and edge probabilities are prerequisites for meaningful edge counts.
- The block representation is bifurcated between GIMPLE and RTL through tagged unions and flags. Using the wrong view for the current IL can corrupt assumptions.
- `aux` pointers are untyped and unmanaged by the structures themselves, so lifetime/cleanup is entirely the pass author's responsibility.
- Many invariants are only enforced by checking assertions in inline helpers like `single_succ_edge()` and `single_pred_edge()`.

## Test/Build Signals
- `STATIC_ASSERT(sizeof(rtl_bb_info) >= sizeof(gimple_bb_info))` is a build-time invariant protecting the chosen union layout.
- Numerous `gcc_checking_assert` calls in inline helpers act as checking-build validation for probability bounds and structural assumptions.
- The header exposes the canonical macros used by many tests indirectly: CFG-sensitive passes depend on these definitions compiling and behaving consistently.
- No pass is registered here, but the helper names and macros are widely surfaced in GCC dumps and diagnostics through downstream users.
