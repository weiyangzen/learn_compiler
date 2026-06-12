# Research: sources/gcc/gcc/symtab-thunks.cc

## Purpose
`symtab-thunks.cc` implements thunk metadata management and thunk expansion. It bridges callgraph thunk nodes to either backend-emitted minimal assembly thunks or generic GIMPLE thunks that adjust `this` or result pointers, invoke the wrapped target, and return according to ABI constraints.

## Important APIs/data structures
- Static globals:
- `vtable_entry_type`: lazily built type used for vtable and offset loads during pointer adjustment.
- `thunks`: GC vector of `unprocessed_thunk` entries for early-recorded thunk metadata.
- `unprocessed_thunk`: `{ cgraph_node *node; thunk_info *info; }`.
- Anonymous `thunk_infos_t`: `function_summary<thunk_info *>` subclass overriding `duplicate` to copy `thunk_info` payloads automatically.
- `thunk_info` implementations: `get_create`, `stream_out`, `stream_in`, `dump`, `hash`, `register_early`, `process_early_thunks`.
- Execution helpers: `thunk_adjust` and `expand_thunk`.
- Cleanup hook: `symtab_thunks_cc_finalize`.

## Control flow
- `get_create` lazily allocates a GC-backed `thunk_infos_t` summary and disables only insertion hooks. Duplication hooks remain enabled so cloned thunk nodes inherit adjustment metadata automatically.
- Early thunk flow is separate from normal summaries. `register_early` snapshots the current `thunk_info` into the `thunks` vector; `process_early_thunks` later reattaches each snapshot via `thunk_info::get_create`, then frees the staging vector.
- `stream_out`/`stream_in` serialize a compact flag word plus the three numeric offsets for LTO use.
- `thunk_adjust` is the core pointer-adjustment builder. It optionally adds a fixed offset, loads a virtual adjustment from the vtable, loads an indirect offset from the object, applies result-side fixed adjustment when needed, and emits a final temporary holding the adjusted pointer.
- `expand_thunk` is the main lowering pipeline:
- Read `thunk_info` from the node and derive the alias target from the sole callee edge.
- If the thunk is a simple `this`-adjusting thunk and the backend advertises `can_output_mi_thunk`, optionally emit direct assembler through `output_mi_thunk`.
- Reject varargs thunks for the generic path with an error.
- Otherwise build a lowered empty function, create argument temporaries, adjust the first argument or the return value as needed, emit a call to the wrapped alias, mark tail-call opportunities, and construct return/control-flow blocks.
- Result-adjusting thunks returning pointers add an explicit null check before applying adjustment so `NULL` stays `NULL`.
- Finish by updating CFG/SSA bookkeeping, marking the node lowered, and clearing `current_function_decl`/`cfun`.
- `symtab_thunks_cc_finalize` resets the lazy global `vtable_entry_type`.

## Dependencies
- Pulls in large parts of GCC middle-end and backend infrastructure: GIMPLE builders/iterators, CFG helpers, SSA update utilities, type layout, target hooks, varasm/output hooks, langhooks, and LTO/data-streamer support.
- Depends on callgraph summaries from `symbol-summary.h` and metadata declarations from `symtab-thunks.h`.

## Integration points
- C++ thunk creation, ABI lowering, and callgraph cloning all depend on this file.
- Backend targets integrate through `targetm.asm_out.can_output_mi_thunk` and `output_mi_thunk`, allowing optimized assembly emission instead of generic IR.
- LTO/PCH flows use the streaming and early-thunk staging paths.
- The generated GIMPLE thunks enter normal GCC lowering, SSA, CFG cleanup, and later RTL expansion pipelines.

## Risks
- `expand_thunk` assumes the node has a callee edge and consistent thunk metadata. Malformed callgraph state would surface here late.
- The file mixes front-end ABI policy, symbol-table summaries, and low-level CFG/GIMPLE construction, so small changes can have wide backend-visible effects.
- Pointer-adjustment code is sensitive to null handling, by-reference returns, static chains, and vtable layout assumptions; ABI regressions are plausible.
- Early thunk staging exists specifically to avoid PCH-summary complexity, which means two metadata paths must stay semantically aligned.

## Test/build signals
- Backend hook usage means target-specific tests should distinguish direct assembler thunks from generic GIMPLE thunks.
- ABI tests involving multiple inheritance, covariant returns, and virtual thunks are key signals.
- The generic path explicitly updates CFG/SSA and verifies flow info, so checking builds with `--enable-checking` should catch structural breakage quickly.
