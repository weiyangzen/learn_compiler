# Research: sources/gcc/gcc/config/rs6000/rs6000-p8swap.cc

## Purpose
`rs6000-p8swap.cc` implements an RS/6000 RTL optimization pass that removes unnecessary doubleword swaps in little-endian VSX code for Power8-class targets. The file is explicitly focused on the pattern where loads and stores naturally introduce `xxswapdi` traffic around permuting VSX memory operations, then tries to prove that whole vector dataflow regions can stay in the swapped representation and therefore do not need those register swaps.

## Important APIs/Data Structures
- `swap_web_entry : public web_entry_base` is the core per-insn analysis record. It stores the instruction pointer plus flags such as `is_relevant`, `is_load`, `is_store`, `is_swap`, `is_live_in`, `is_live_out`, `contains_subreg`, `is_128_int`, `is_call`, `is_swappable`, `special_handling`, `web_not_optimizable`, and `will_delete`.
- `special_handling_values` enumerates rewrite categories such as `SH_CONST_VECTOR`, `SH_SUBREG`, `SH_NOSWAP_LD`, `SH_NOSWAP_ST`, `SH_EXTRACT`, `SH_SPLAT`, `SH_XXPERMDI`, `SH_CONCAT`, and `SH_VPERM`.
- Dataflow/web construction helpers:
  - `union_defs`
  - `union_uses`
  - `chain_contains_only_swaps`
  - `mark_swaps_for_removal`
- Instruction classifiers:
  - `insn_is_load_p`
  - `insn_is_store_p`
  - `insn_is_swap_p`
  - `insn_is_swappable_p`
  - `quad_aligned_load_p`
  - `quad_aligned_store_p`
  - `const_load_sequence_p`
- Rewrite helpers:
  - `handle_special_swappables`
  - `replace_swap_with_copy`
  - `replace_swapped_aligned_load`
  - `replace_swapped_aligned_store`
  - `replace_swapped_load_constant`
- Pass entry points:
  - `rs6000_analyze_swaps`
  - `pass_data_analyze_swaps`
  - `pass_analyze_swaps`
  - `make_pass_analyze_swaps`

## Control Flow
The main execution path is `rs6000_analyze_swaps (function *fun)`.

1. It builds DF DU/UD chains, then runs a pre-pass `recombine_lvx_stvx_patterns (fun)` so later analysis sees unsplit load/store intent instead of already-lowered fragments.
2. It rebuilds dataflow, allocates a `swap_web_entry` array indexed by insn UID, and scans all non-debug insns.
3. During the first scan it detects vector-related uses/defs, unions connected instructions into “webs”, classifies loads/stores/swaps, and assigns special handling requirements for swappable but order-sensitive operations.
4. It then marks whole webs as unoptimizable if any member is live-in/live-out, involves calls, 128-bit integer traffic, unsupported subregs, unsupported non-swap operations, or invalid load/store relationships.
5. For optimizable webs it marks swaps for deletion and rewrites special cases so they remain semantically correct in the swapped representation.
6. Marked swaps are not simply erased; `replace_swap_with_copy` replaces them with register copies and rescans DF so later generic optimization can clean up safely.
7. A second RTL walk rebuilds UD chains and looks for aligned load/store patterns where a swap plus memory op can be replaced by an unswapped aligned memory op.
8. A third RTL walk looks for swap(load(constant)) sequences and rewrites them as loads of already-swapped constants.

The pass gate is narrow: `optimize > 0`, little-endian only, `TARGET_VSX`, not `TARGET_P9_VECTOR`, and `rs6000_optimize_swaps`.

## Dependencies
- GCC RTL and dataflow infrastructure: `rtl.h`, `df.h`, `tree-pass.h`, and `web_entry_base`/union-find support from `df.h`.
- Target feature macros such as `TARGET_VSX`, `TARGET_P9_VECTOR`, `BYTES_BIG_ENDIAN`, and `rs6000_optimize_swaps`.
- RTL mutation/rescan helpers like `df_insn_rescan`, `df_insn_delete`, and deferred rescan mode.
- The file uses `dump_file` for optional diagnostics and includes a local `FIXME` around imperfect mode recovery from DF mentions.

## Integration Points
- `rs6000-protos.h` exports `make_pass_analyze_swaps`, making this pass visible to RS/6000 pass registration code.
- `rs6000-passes.def` inserts the pass before `pass_cse`, which matches the file comment that it should run early and leave safe copy-style cleanup for later generic optimization.
- The rewrites are intentionally phrased in normal RTL terms so later passes such as propagation/CSE can finish simplification.

## Risks
- The optimization is correctness-sensitive because it changes the assumed in-register element order rather than just deleting redundant instructions.
- The pass is intentionally conservative; calls, live-ins/live-outs, 128-bit integer/vector cases, and unsupported subregs all disable optimization for a web.
- It depends heavily on accurate DF chains plus repeated `df_*` rebuild/rescan cycles after mutating RTL.
- The in-file `FIXME` notes that call-fed DImode mentions can force over-conservative web formation because the true vector use mode is hard to recover from DF metadata alone.

## Test/Build Signals
- `pass_data_analyze_swaps` is an RTL pass with `TODO_df_finish`, so successful compilation depends on the pass fitting cleanly into GCC’s RTL pipeline.
- The file emits detailed dump output (`dump_swap_insn_table`) before and after web analysis, which is a strong debugging signal when validating behavior.
- Extensive `gcc_assert` usage protects assumptions about instruction form, reaching definitions, and rewrite preconditions.
- There is no self-contained test harness in the file; the practical validation signals are successful GCC build, stable RTL dumps, and backend test coverage that exercises Power8 little-endian VSX code generation.
