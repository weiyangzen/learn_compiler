# Research: sources/gcc/gcc/m2/plugin/m2rte.cc

## Purpose
Implements a GCC plugin pass that detects Modula-2 runtime-exception helper calls that are inevitable from the first basic block of reachable functions, then delegates whole-program reachability analysis to `rtegraph`.

## Important APIs/data structures
- `m2_runtime_error_calls[]`: static allowlist of runtime exception function names for PIM and ISO dialects.
- Helpers: `strend`, `is_constructor`, `is_external`, `is_rte`, `examine_call`, `examine_function_decl`.
- GCC pass class `pass_warn_exception_inevitable : public gimple_opt_pass`.
- Entry points: `analyse_graph` for `PLUGIN_FINISH`, `plugin_init` for registration.

## Control flow
- During pass execution, the plugin creates or looks up a graph node for the current function, records constructor/external status, then scans statements in the first basic block only.
- Each gimple call is classified as either a known runtime exception or a normal function call and recorded in `rtegraph`.
- On plugin finish, `analyse_graph` calls `rtegraph_discover()` then `rtegraph_finish()`.
- `plugin_init` checks GCC version compatibility, initializes the graph, and inserts the pass after `*warn_function_noreturn`.

## Dependencies
- Heavy dependence on GCC plugin headers (`tree-pass.h`, `gimple.h`, `plugin.h`, `context.h`, etc.).
- Depends on external `rtegraph.h` APIs not included in this file set.

## Integration points
- Hooks into GCC's pass manager and plugin lifecycle.
- Uses naming conventions from Modula-2-generated symbols (`_M2_*_init`, `_M2_*_finish`) to identify constructors.
- Collects cross-function call information for later graph reachability analysis.

## Risks
- The pass deliberately returns after the first basic block, so later inevitable exception paths are ignored by design.
- Name-based matching is brittle: any runtime helper rename requires updating the static list.
- The plugin assumes `DECL_NAME` exists for relevant calls and functions before classification.

## Test/build signals
- Must compile against the exact GCC plugin API version checked in `plugin_init`.
- The strongest behavioral signal is correct pass registration and expected `rtegraph` output after plugin finish.
