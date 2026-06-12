# Research: sources/gcc/gcc/analyzer/kf-analyzer.cc

## Purpose
Implements analyzer-internal `__analyzer_*` known functions used for debugging, exploratory diagnostics, and DejaGnu regression tests.

## Important APIs/Data Structures
- `kf_analyzer_break`, `kf_analyzer_describe`, `kf_analyzer_dump_capacity`, `kf_analyzer_dump_escaped`, `kf_analyzer_dump_named_constant`, `kf_analyzer_dump_path`, `kf_analyzer_dump_region_model`, `kf_analyzer_eval`, `kf_analyzer_get_unknown_ptr`.
- `dump_path_diagnostic`: trivial pending diagnostic that forces path emission and exposes the final `program_state`.
- `register_known_analyzer_functions`: registers all handlers into `known_function_manager`, including `make_kf_strlen()` for `__analyzer_get_strlen`.

## Control Flow
- Each handler first validates arity and often exits if no `region_model_context` is available.
- Most implementations emit direct warnings or errors describing internal analyzer state rather than mutating the model heavily.
- `__analyzer_dump_path` queues a pending diagnostic so the normal path-emission pipeline renders the path.
- `__analyzer_get_unknown_ptr` materializes an unknown svalue and writes it to the call LHS.

## Dependencies
- Analyzer runtime: `known_function`, `call_details`, `region_model`, `program_state`, `pending_diagnostic`.
- GCC diagnostics/pretty-printer support and signal handling for `__analyzer_break`.

## Integration Points
- Called from `register_known_functions` in `kf.cc`.
- Primarily supports analyzer developers and tests rather than user programs.
- `__analyzer_dump_exploded_nodes` is a placeholder; actual postprocessing happens elsewhere in the exploded-graph pipeline.

## Risks
- Some handlers intentionally emit diagnostics on every use, so accidental exposure outside tests could be noisy.
- `__analyzer_break` raises `SIGINT`, which is useful for debugging but disruptive if triggered unexpectedly.
- Several routines depend on recoverable context; without it they silently no-op.

## Test/Build Signals
- File comments explicitly reference DejaGnu use.
- Built under `ENABLE_ANALYZER`.
- Contains dedicated helpers for dump/eval-style warning text, making it a direct test harness for analyzer internals.
