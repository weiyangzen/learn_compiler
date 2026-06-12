# Research: sources/gcc/gcc/tracer.cc

## Purpose

`tracer.cc` implements GCC's tracer optimization pass for superblock formation via tail duplication. It analyzes profile/frequency information in the CFG, builds likely traces, duplicates profitable blocks, and requests follow-up CFG cleanup when the pass changes control flow.

## Important APIs/Data Structures

- Local analysis helpers:
  - `analyze_bb`
  - `better_p`
  - `find_best_successor`
  - `find_best_predecessor`
  - `find_trace`
  - `tail_duplicate`
- Exported helper:
  - `transform_duplicate(basic_block bb, basic_block bb2)`
- Global/static state:
  - `probability_cutoff`
  - `branch_ratio_cutoff`
  - `bb_seen`
  - `can_duplicate_bb`
- Pass wiring:
  - `pass_data_tracer` with `TV_TRACER` and `TODO_update_ssa`
  - `pass_tracer : gimple_opt_pass`
  - `make_pass_tracer`

## Control Flow

`pass_tracer::gate` enables the pass only when optimization is on and both `flag_tracer` and `flag_reorder_blocks` are set. `execute` first rejects degenerate CFGs, marks DFS back edges, optionally dumps the CFG, and then runs `tail_duplicate`.

`tail_duplicate` is the core algorithm. It sizes bookkeeping vectors, allocates `bb_seen` and `can_duplicate_bb`, initializes original/copy tables, derives probability thresholds from either feedback-driven or static params, and scans all basic blocks. For each block it estimates instruction count, caches duplication eligibility, accumulates weighted instruction coverage, and inserts eligible blocks into a Fibonacci heap keyed by frequency.

The main loop repeatedly extracts the hottest unseen block, builds a bidirectional trace with `find_trace`, marks coverage, and for each later trace block decides whether to duplicate it. Duplication only occurs for multi-predecessor blocks that remain duplicable and are not loop headers. When duplication happens, `transform_duplicate` clones the block in the CFG, redirects the trace to the copy, and reinserts the original into the heap because its predecessor profile changed. The pass stops when dynamic coverage or maximum growth limits are reached, then frees temporary tables and returns whether the CFG changed.

When `execute` sees a change, it invalidates dominator info, marks loop state as needing fixup, and returns `TODO_cleanup_cfg`; otherwise it returns `0`.

## Dependencies

- Core GIMPLE/CFG infrastructure from headers such as `cfghooks.h`, `cfganal.h`, `tree-cfg.h`, `tree-ssa.h`, `cfgloop.h`, and `gimple-iterator.h`.
- Profile and branch-probability infrastructure from `profile.h`.
- Pass framework from `tree-pass.h`.
- Heap and allocation helpers from `fibonacci_heap.h` and `alloc-pool.h`.
- `tracer.h` for exported declarations.
- Timer catalog dependency through `TV_TRACER` declared in `timevar.def`.

## Integration Points

- The pass is a standard `gimple_opt_pass`, so it integrates directly with GCC's pass manager.
- `transform_duplicate` is exported for use by related CFG-manipulating code that needs tracer-style duplication semantics.
- Profile data strongly affects behavior through `profile_status_for_fn`, edge counts, edge probabilities, and tracer parameters.
- The pass cooperates with later cleanup by returning `TODO_cleanup_cfg` and `TODO_update_ssa`.
- Debugging integrates via `dump_file` and `brief_dump_cfg`.

## Risks

- The algorithm depends heavily on initialized profile counts and probabilities. Missing profile data causes early rejection in best-edge selection.
- Tail duplication can inflate code size; the pass bounds this with `param_tracer_max_code_growth`, but mis-tuned params can still shift compile-time or code-size behavior significantly.
- Loop-header duplication is explicitly blocked because it can damage loop structure, indicating CFG correctness is delicate in this area.
- The file uses mutable static state (`bb_seen`, `can_duplicate_bb`, thresholds), which keeps the implementation simple but makes the pass stateful within a compilation.

## Test/Build Signals

- The pass advertises timing through `TV_TRACER`, so `-ftime-report` style output should expose its cost when enabled.
- CFG dump output is available through `dump_file`, showing seeds, traces, duplicates, and coverage progress.
- Successful execution depends on SSA/CFG update hooks such as `TODO_update_ssa` and `TODO_cleanup_cfg`, making end-to-end optimizer test runs the meaningful validation path.
- The gating conditions and parameter cutoffs provide clear toggles for pass-on/pass-off regression coverage.
