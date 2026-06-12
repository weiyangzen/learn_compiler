# Research: sources/gcc/gcc/symtab-thunks.h

## Purpose
`symtab-thunks.h` declares the metadata interface for thunk nodes in GCC's symbol table. It captures the adjustments needed for `this`-adjusting and result-adjusting thunks and exposes the APIs used to store, serialize, recover, and eventually expand thunk nodes.

## Important APIs/data structures
- `thunk_info`: stores thunk adjustment semantics:
- `fixed_offset`, `virtual_value`, `indirect_offset` describe constant, vtable-based, and object-indirect pointer adjustments.
- `alias` points at the wrapped method or alias target.
- `this_adjusting` distinguishes `this`-adjusting from result-adjusting thunks.
- `virtual_offset_p` indicates whether `virtual_value` is meaningful.
- Value semantics are explicit: copy constructor, copy assignment, equality/inequality operators, and `hash()`.
- Diagnostic/streaming surfaces: `dump`, `stream_out`, `stream_in`.
- Summary accessors: `get`, `get_create`, `remove`, `release`.
- Early-recording lifecycle: `register_early` and `process_early_thunks`.
- Expansion entry point: `expand_thunk(cgraph_node *, bool, bool)`.

## Control flow
- Clients obtain or allocate metadata through `get`/`get_create`, mutate the fields, and later either serialize or expand the thunk.
- Early-created thunks can be recorded with `register_early` and later attached to actual nodes through `process_early_thunks`, which avoids depending on PCH summary streaming.
- `expand_thunk` is declared here as the final lowering step from metadata plus callgraph node to emitted thunk code.
- Inline helpers forward removal and release to the `symtab->m_thunks` summary store.

## Dependencies
- Depends on GCC symbol-table types `cgraph_node`, `tree`, and the global `symtab`.
- Uses `function_summary` storage declared in `symbol-summary.h`.
- Streaming hooks depend on LTO streamer block types.
- Uses `HOST_WIDE_INT` and GTY annotations for GC compatibility.

## Integration points
- C++ ABI and callgraph code can annotate thunk nodes with `thunk_info` before expansion.
- LTO/PCH infrastructure can serialize and deserialize thunk adjustments through the streaming methods.
- The symbol-table summary makes thunk metadata follow callgraph node identity rather than being stored directly on declarations.

## Risks
- `alias` is copied but intentionally ignored by `operator==`, so equality/hash are about adjustment shape, not exact target identity. Callers must understand that distinction.
- The inline `remove` assumes the thunk summary exists and is initialized.
- The metadata has enough flexibility to represent invalid combinations, such as inconsistent `virtual_offset_p` and `virtual_value`; validation is deferred to producers and expanders.

## Test/build signals
- The presence of dump, hash, and LTO streaming methods indicates the main validation paths are thunk dumping, cloning/serialization round-trips, and successful expansion during code generation.
- No standalone test code exists in the header; ABI and devirtualization tests that force thunk generation are the practical signals.
