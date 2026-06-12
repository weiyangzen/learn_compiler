# Research: sources/gcc/gcc/tree-vrp.cc

## Purpose
This file implements GCC's value range propagation support routines and the pass drivers for ranger-based VRP, early VRP, and fast VRP. It combines utility functions for comparing symbolic values and switch-case lookup with the actual dominator-walk folding engines that simplify GIMPLE based on inferred ranges and remove `__builtin_unreachable`-guarded dead paths.

## Important APIs/Data Structures
- Unreachable-path cleanup:
  - `class remove_unreachable`
  - methods `maybe_register`, `handle_early`, `fully_replaceable`, `remove`, `remove_and_update_globals`
- Range/value utilities exported via the header:
  - `compare_values`, `compare_values_warnv`
  - `intersect_range_with_nonzero_bits`
  - `find_case_label_index`
  - `find_case_label_range(gswitch*, tree, tree, size_t*, size_t*)`
  - `find_case_label_range(gswitch*, const irange *)`
  - `overflow_comparison_p`
- Internal helpers:
  - `get_single_symbol`
  - `overflow_comparison_p_1`
  - `struct case_info`
- Folding engines:
  - `class rvrp_folder : public substitute_and_fold_engine`
  - `class fvrp_folder : public substitute_and_fold_engine`
- Pass entry points and pass objects:
  - `execute_ranger_vrp`
  - `execute_fast_vrp`
  - `pass_vrp`
  - `make_pass_vrp`, `make_pass_early_vrp`, `make_pass_fast_vrp`

## Control Flow
The first major control path is dead-path elimination around `__builtin_unreachable`. `remove_unreachable::maybe_register` inspects a conditional's successors, detects when exactly one arm ends in an unreachable block, and either processes it immediately (`handle_early`) or records the source/destination pair for final processing. Early processing is conservative: `fully_replaceable` verifies that exported SSA names and their dependencies are dominated by the guarded branch and are not reused in unsafe ways before the condition is rewritten and local DCE is triggered.

Final cleanup goes through either `remove()` or `remove_and_update_globals()`. `remove()` rewrites registered conditions to constants and optionally updates a single replaceable exported name's range. `remove_and_update_globals()` is more ambitious: it checks whether each unreachable-derived condition dominates function exit, accumulates exported names, rewrites conditions, runs DCE on contributing defs, then recomputes global ranges by unioning ranges at all remaining uses plus the exit range.

The utility layer then implements several range operations:
- `intersect_range_with_nonzero_bits` narrows a range or anti-range against a bitmask of bits known possibly nonzero.
- `compare_values_warnv` compares constants, symbolic `SSA_NAME +/- CST` expressions, and pointers where possible, with explicit strict-overflow tracking.
- `overflow_comparison_p` recognizes unsigned wraparound comparisons of the form `x CODE (x + C)` and synthesizes an equivalent narrowed constant bound useful to VRP without rewriting the IL.
- The `find_case_label_*` helpers binary-search switch labels and map scalar or range information to reachable case labels.

The pass-execution layer has two folding strategies. `execute_ranger_vrp` builds full loop/SCEV/dominator context, enables a `gimple_ranger`, runs `phi_analysis`, creates an `rvrp_folder`, performs substitute-and-fold, clears SCEV caches, removes unreachable paths while updating globals, optionally records IPA return-value ranges, dumps ranger state when requested, and then tears down ranger and loop state.

`execute_fast_vrp` uses a lighter `dom_ranger` and `fvrp_folder`, avoiding the heavier loop/SCEV setup. It still installs a range query and relation oracle, runs substitute-and-fold, optionally removes registered unreachable paths, and restores function state.

`pass_vrp::execute` selects between the full ranger path and the fast path based on whether the pass instance is the dedicated fast-VRP pass or whether the function exceeds `param_vrp_block_limit`, issuing a warning when it automatically falls back to the fast algorithm.

## Dependencies
- Extensive GCC middle-end infrastructure: CFG, SSA, GIMPLE, dominance, loops, scalar evolution, ranger, GORI import/export information, DCE, pointer equivalence, IPA range recording, and substitute/fold machinery.
- Includes `vr-values.h`, `gimple-range.h`, `gimple-range-path.h`, `value-pointer-equiv.h`, and related headers that provide the range-query and folding framework this file coordinates.

## Integration Points
- This file is the bridge between generic range-query engines (`gimple_ranger`, `dom_ranger`) and the VRP passes exposed to GCC's pass manager.
- `remove_unreachable` is explicitly documented as shared logic used by both VRP and ranger-based simplification to eliminate dead `__builtin_unreachable` branches and reflect global range consequences.
- IPA integration appears in `execute_ranger_vrp`, where discovered return-value ranges are recorded and may produce a detected `returns_nonnull` attribute.
- Switch simplification, overflow-test recognition, and symbolic comparison helpers are reusable support APIs for other range-aware optimizations.

## Risks
- The early unreachable-removal path is intentionally conservative but still subtle; domination and use-count reasoning mistakes would change program semantics by globalizing ranges too early.
- `remove_and_update_globals()` unions ranges across remaining uses to rebuild a global range. If any use-site range query is stale or imprecise, the resulting global range can be too wide or too narrow.
- `compare_values_warnv()` mixes integer, symbolic, and pointer reasoning and relies on overflow rules and warning-suppression bits; this is fertile ground for target- or language-mode-dependent corner cases.
- The full and fast VRP paths do not share identical infrastructure, so behavior skew between `execute_ranger_vrp` and `execute_fast_vrp` is a maintenance risk.

## Test/Build Signals
- Pass metadata (`pass_data_vrp`, `pass_data_early_vrp`, `pass_data_fast_vrp`) and TODO flags provide direct integration signals with the pass manager.
- Automatic fallback to fast VRP emits a warning tied to `--param=vrp-block-limit`, which is a visible runtime/build signal in large functions.
- The file contains many `gcc_checking_assert` and state assumptions around condition forms, GORI export handling, and edge lookup; checking builds and GCC VRP regression suites are the main validation mechanisms.
