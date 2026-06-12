# Research: sources/gcc/gcc/cgraphunit.cc

## Purpose
`cgraphunit.cc` is GCC's whole-unit orchestration layer for symbol-table and callgraph processing. It bridges front-end finalization with middle-end analysis, interprocedural optimization, LTO streaming, function expansion, and final symbol emission.

## Important APIs/Data Structures
- `vec<cgraph_node *> cgraph_new_nodes` buffers newly created functions so passes do not have to be re-entrant.
- `enqueue_node`, `symbol_table::process_new_functions`, and `analyze_functions` implement the reachability/worklist engine over `symtab_node`, `cgraph_node`, and `varpool_node`.
- `cgraph_node::finalize_function`, `add_new_function`, `analyze`, `expand`, and `assemble_thunks_and_aliases` define the main lifecycle of a function body.
- `symbol_table::compile` and `symbol_table::finalize_compilation_unit` are the top-level drivers.
- `first_analyzed`, `first_analyzed_var`, and the queued-node sentinel preserve progress across repeated analysis passes.

## Control Flow
Front ends call `finalize_function`/`finalize_decl`, which mark symbols defined and enqueue trivially needed work. `finalize_compilation_unit` then finalizes size helpers, resolves aliases, lowers and analyzes reachable functions and variables, prunes unreachable nodes, emits early debug, and finally calls `compile`. `compile` runs IPA passes, handles LTO streaming, marks output functions, expands them in callgraph order, emits variables and weakrefs, and verifies that bodies and clones were cleaned up.

## Dependencies
This file is tightly coupled to GCC middle-end subsystems: GIMPLE/SSA, CFG hooks, pass manager, LTO streamer, coverage, debug hooks, symbol summaries, alias handling, OpenMP offload, and plugin callbacks. It also relies on numerous target and language hooks when resolving expansion and assembler emission behavior.

## Integration Points
- Front ends enter through `finalize_function`, `varpool_finalize_decl`, and `finalize_compilation_unit`.
- IPA and late tree/RTL pipelines enter through `g->get_passes()`.
- LTO/offload modes are integrated through `ipa_write_summaries`, streamer hooks, and target LTO start/end hooks.
- Debug info generation is interleaved through deferred inline hooks, early debug hooks, and dedicated dump-file helpers.

## Risks
The file is state-machine heavy: behavior changes across `PARSING`, `CONSTRUCTION`, `IPA`, `EXPANSION`, and `FINISHED`. Alias/comdat handling, late-added functions, thunk expansion, and LTO partitioning are all easy places for subtle regressions. It also mixes explicit garbage collection with mutable graph state, so missing queueing or cleanup can leave stale bodies, unreleased clones, or incorrect reachability.

## Test/Build Signals
This file is central GCC infrastructure, so failures usually surface as ICEs, dump mismatches, missing output, or LTO/plugin regressions rather than isolated unit-test failures. Internal checks such as `gcc_assert`, `internal_error`, dump output, plugin callbacks, and pass-timing sections are the strongest in-file signals that the pipeline is expected to remain internally consistent.
