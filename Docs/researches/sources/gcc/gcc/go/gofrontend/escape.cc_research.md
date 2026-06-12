# Research: sources/gcc/gcc/go/gofrontend/escape.cc

## Purpose
`escape.cc` implements gccgo's escape-analysis pipeline, modeled after the Go compiler's algorithm. It discovers mutually recursive analysis units, builds an assignment/connectivity graph across frontend IR nodes, floods that graph to infer heap/return escaping, and tags functions with reusable parameter escape notes.

## Important APIs/data structures
- `Node` is the core graph vertex abstraction. A node can wrap a `Named_object`, `Expression`, `Statement`, or synthetic indirect edge. It owns `Escape_state`, cached `encoding_`, and optional `child_`.
- `Node::Escape_state` stores the defining function, inbound flows, synthetic return nodes, loop depth, extra-loop-depth tracking, current `Level`, and a flood-visit id.
- `Level` in `escape.h` is heavily used here to track address-taking versus dereference depth during flooding.
- `Escape_context` holds per-analysis-set state: the current function, recursion flag, global sink node, loop depth, destination roots, tracked non-escaping nodes, and flood recursion bookkeeping.
- Discovery/analysis helpers are `Escape_analysis_discover`, `Escape_discover_expr`, `Escape_analysis_loop`, `Escape_analysis_assign`, `Escape_analysis_flood`, and `Escape_analysis_tag`.
- Public entry points on `Gogo` are `analyze_escape`, `discover_analysis_sets`, `assign_connectivity`, `propagate_escape`, `tag_function`, `reclaim_escape_nodes`, plus helper routines like `move_to_heap`.
- Escape-note conversion uses `Escape_note::make_tag` and `Escape_note::parse_tag` to persist summary information across package boundaries.

## Control flow
- `Gogo::analyze_escape` is the top-level driver. It bails out on prior errors and normally only runs when allocation optimization is enabled, except while compiling the runtime.
- The first phase is SCC discovery: `discover_analysis_sets` traverses functions/declarations, and `Escape_analysis_discover` computes strongly connected groups so recursive functions are analyzed together.
- For each analysis set, `analyze_escape` allocates an `Escape_context`, then runs the assign phase by calling `assign_connectivity` on each function in reverse order.
- The assign phase traverses statements and expressions, converting semantics into graph edges. `Escape_analysis_assign::statement` models returns, defers, closures, loops, labels, temporaries, and assignments; `expression` handles per-expression bookkeeping; `call` models direct, indirect, builtin, runtime, and tagged-call flows; `assign` and `assign_deref` normalize lvalues/rvalues into flow edges via `flows`.
- After connectivity is built, the flood phase walks each destination root in `context->dsts()`. `propagate_escape` seeds `Escape_analysis_flood::flood(Level::From(0), ...)`, which recursively follows `flows`, adjusts `Level` across address-of and dereference operations, compares loop scopes, marks values as `ESCAPE_NONE`, `ESCAPE_RETURN`, or `ESCAPE_HEAP`, and calls `move_to_heap` when an addressable object must outlive its scope.
- The driver refloods to a fixpoint if any root encoding increases, then runs `tag_function` across the set so function receivers/parameters receive serialized escape notes for later imports.
- Finally, optional debug printing reports non-escaping nodes, and `reclaim_escape_nodes` releases all cached `Node` objects once the package is finished with analysis data.

## Dependencies
- Depends on the main frontend IR: `gogo.h`, `types.h`, `expressions.h`, and `statements.h`.
- Depends on `escape.h` for graph/data declarations and shared constants.
- Uses `ast-dump.h` to format nodes for diagnostics and debugging.
- Uses `lex.h`, `go-diagnostics.h`, and `go-sha1.h` for note parsing/debug filtering and reporting.
- Uses `go-optimize.h` for the optimization flag that gates analysis.
- Uses STL containers and recursion bookkeeping extensively (`std::set`, `std::vector`, `std::stack`, `std::stringstream`).

## Integration points
- Function types are annotated in place with escape notes, which `export.cc` later serializes through `Export::write_escape`.
- Imported escape notes are consumed during `Escape_analysis_assign::call` via `assign_from_note`, letting calls to already-tagged functions avoid reanalyzing their bodies.
- Heap decisions affect later lowering because nodes/variables marked escaping trigger `move_to_heap` and address-taken behavior that backend lowering must honor.
- Debugging is integrated with AST dumping through `Node::ast_format`, producing gc-like messages keyed off actual frontend expressions and statements.

## Risks
- This file encodes a large amount of frontend semantic knowledge by hand: builtins, runtime helpers, closure capture, interface conversions, slicing, field references, array indexing, temporaries, and loop depth. New expression kinds can easily become unsafely conservative or unsafely optimistic if not modeled here.
- Node identity is cached globally by raw pointers. That simplifies cross-pass sharing but makes lifetime assumptions strict; stale IR pointers would corrupt analysis.
- The algorithm mixes local graph structure with imported summary notes. Incorrect note encoding/decoding can silently skew interprocedural results.
- The flood phase has many special-case escape transitions. Bugs here are high impact because they decide stack versus heap placement and parameter-result leakage summaries.
- Debug-only hashes and selective analysis paths in `analyze_escape` can intentionally skip analysis for unmatched functions, so tooling must understand that tagged-but-unanalyzed functions are possible in debug workflows.

## Test/build signals
- Build signal is broad: this file touches most frontend IR classes and many helper APIs, so interface drift usually fails compilation quickly.
- Runtime signal includes `debug_escape_level` traces, `debug_escape_hash` filtering, `go_assert` invariants, and user-visible heap-move or leak diagnostics during debugging.
- Cross-file signal is important: successful export/import of function escape notes and correct backend stack/heap lowering depend on this file's results even though no file-local unit tests are referenced here.
