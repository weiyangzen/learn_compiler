# Research: sources/gcc/gcc/ipa-split.cc

## Purpose
This file implements GCC’s function-splitting pass for partial inlining. It looks for a cold or infrequent region of a function that can be outlined into `func.part`, leaving a smaller, more inline-friendly header in the original function.

## Important APIs/Data Structures
- Per-basic-block metrics:
  - `class split_bb_info` with `size` and `time`.
  - `bb_info_vec` stores those metrics for the current function.
- Split candidate representation:
  - `class split_point` stores header/split size and time, arguments to pass, entry block, entry count, split block set, and whether the split part computes the return value.
  - `best_split_point` records the chosen candidate.
- Supporting state:
  - `forbidden_dominators`: blocks that must not dominate a split point because they would block certain simplifications.
  - `stack_entry`: DFS state used by `find_split_points()`.
- Main procedures:
  - `find_return_bb()`
  - `find_split_points()`
  - `consider_split()`
  - `verify_non_ssa_vars()`
  - `split_function()`
  - `execute_split_functions()`
- Pass registration:
  - `make_pass_split_functions()`
  - `make_pass_feedback_split_functions()`

## Control Flow
1. `execute_split_functions()` is the main entrypoint. It first rejects unsupported or low-value cases such as `noreturn`, `malloc`, `returns_twice`, `main`, unlikely-executed functions, non-versionable bodies, nested functions, `noinline`, user-section functions, and unsplittable strub contexts.
2. If the function is a plausible partial-inlining target, the pass computes dominators, initializes `forbidden_dominators`, and scans every basic block to estimate statement size/time and detect forbidden builtins or ThreadSanitizer exit placement.
3. `find_return_bb()` identifies the canonical return block shape that splitting can preserve.
4. `find_split_points()` performs a DFS over the CFG treated as an undirected graph, effectively looking for articulation points whose dominated region could become the split tail. It accumulates:
   - visited block sets,
   - SSA names set and used,
   - non-SSA variable usage,
   - aggregate size/time for the prospective tail.
5. Each candidate articulation is passed to `consider_split()`, which applies a long list of legality and profitability checks:
   - entry frequency must be low enough,
   - header cannot be empty,
   - entry PHIs must be compatible,
   - only passable SSA parameter values may cross the split boundary,
   - call overhead must not erase the win,
   - resulting header must still be inline-sized,
   - COMDAT duplication must stay bounded,
   - non-SSA dataflow and return-value handling must be representable,
   - the split point must not be dominated by a forbidden block.
6. The best legal candidate is stored in `best_split_point`, preferring lower entry count and then larger extracted tail.
7. If a candidate exists, `split_function()` creates a versioned clone containing the split region, rewrites CFG edges so the original function calls the clone, adjusts parameters and return handling, repairs debug/clobber statements, handles TSAN exit insertion, and recomputes function summary information.
8. The early pass and the feedback pass share the same implementation; the feedback variant adds `TODO_rebuild_cgraph_edges` when a split happened and is gated to run when profile data is available.

## Dependencies
- The pass uses broad GIMPLE and CFG infrastructure: dominance, SSA, PHIs, block splitting, cloning, inlining summaries, loop metadata, and profile counts.
- `ipa_fn_summaries` influences whether a function is already considered inlinable.
- Clone creation depends on callgraph versioning and `ipa_param_adjustments`.
- The pass is aware of sanitizer internals via `IFN_TSAN_FUNC_EXIT` and of security-oriented strub contexts via `ipa-strub.h`.

## Integration Points
- The pass rewrites both IR and callgraph state by creating a version clone and replacing the extracted region with a call.
- Partial inlining profitability is tied to the inliner’s size thresholds and summary data, so this pass is tightly coupled to GCC’s inlining pipeline.
- It preserves debug and ABI-sensitive behavior through parameter-adjustment metadata, return-slot handling, and COMDAT-group management.
- The two pass registrations place the transformation in different pipeline positions depending on whether profile feedback is available.

## Risks
- The legality checks are intricate and rely on many invariants about SSA form, PHIs, return-block shape, debug/clobber statements, and clone versionability.
- The algorithm only supports passing SSA parameter values across the boundary; many otherwise-beneficial splits are rejected, and any accidental relaxation here could miscompile.
- Return-value rewriting is especially delicate for aggregates, `DECL_BY_REFERENCE`, and shared return blocks.
- Sanitizer handling is narrow: unexpected `TSAN_FUNC_EXIT` placement causes the pass to bail out entirely.
- The articulation-based search is heuristic, not exhaustive profitability modeling; it can miss profitable splits or choose brittle ones if size/time estimates are off.

## Test/Build Signals
- The file is rich in `dump_file` diagnostics, which indicates active regression debugging support for split-point selection and CFG rewriting.
- It returns standard cleanup TODO flags and explicitly rebuilds cgraph edges in the feedback variant, so pass-pipeline integration is a primary correctness signal.
- The large number of early bailout messages suggests dedicated tests likely cover individual refusal reasons as much as successful transformations.
- The pass touches cloning, SSA repair, profile data, sanitizers, and COMDAT handling, so successful GCC bootstrap and partial-inlining regression runs are the strongest practical validation surface.
