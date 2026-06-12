# Research: sources/gcc/gcc/go/gofrontend/escape.h

## Purpose
`escape.h` declares the data model for gccgo escape analysis: abstract escape levels, graph nodes, note encoding helpers, and per-analysis-set context state.

## Important APIs/data structures
- `MIN_LEVEL` defines the floor used when loops create arbitrarily recursive escape paths.
- `Level` is a small value object carrying `value_` and `suffix_value_`. Its operations `increase`, `decrease`, `copy`, `min`, and `From` encode the algorithm's notion of dereference depth and copied-content depth.
- `Node` models graph vertices for named objects, expressions, statements, and synthetic indirect nodes.
- `Node::Escape_state` stores the current function, inbound flow set, synthetic return nodes, loop depth, extra-loop-depth maximum, current `Level`, and a flood-visit id.
- `Node::Escapement_encoding` defines the persisted escape lattice: `ESCAPE_UNKNOWN`, `ESCAPE_NONE`, `ESCAPE_RETURN`, `ESCAPE_HEAP`, and `ESCAPE_NEVER`.
- `Node` exposes formatting helpers (`ast_format`, `details`, `op_format`), type/location queries, lazy `state(...)` allocation, encoding getters/setters, size heuristics, sink detection, factory methods, and encoding helpers such as `max_encoding` and `note_inout_flows`.
- Static caches `objects`, `expressions`, `statements`, and `indirects` centralize node interning and cleanup.
- Bitfield constants such as `ESCAPE_BITS`, `ESCAPE_MASK`, `ESCAPE_CONTENT_ESCAPES`, `ESCAPE_RETURN_BITS`, and per-output tag widths define the external encoding format.
- `Escape_note` converts between integer encodings and textual tags.
- `Escape_context` stores `Gogo*`, current function, recursion flag, sink node, loop depth, destination roots, potentially non-escaping nodes, and flood recursion counters.

## Control flow
- This header mostly defines state and contracts; the operational pipeline lives in `escape.cc`.
- `Level` methods are designed to be pure transformations used during flooding.
- `Node` is explicitly lazy: state is created on first use, and caches mean repeated references to the same IR entity share the same escape bookkeeping.
- `Escape_context` is built per analysis set and mutated as assign/flood phases discover destinations, track possible non-escaping nodes, and recurse through the graph.
- Escape encodings are intentionally packed because they are exported in function notes and consumed later across package boundaries.

## Dependencies
- Includes `gogo.h` because `Escape_context` stores `Gogo*` and uses frontend location/type objects.
- Forward-declares `Named_object`, `Expression`, `Statement`, and `Escape_context` to keep the node declaration manageable.
- Relies on STL containers for `std::set`, `std::vector`, and the unordered-map/set macros provided by the frontend support headers transitively included via `gogo.h`.

## Integration points
- `Node::Escapement_encoding` and the tag bit constants are part of the import/export contract; comments explicitly warn that enum values must not change.
- `Node` factories let the implementation treat variables, expressions, statements, and synthetic dereferences uniformly during graph construction.
- `Escape_context::init_retvals`, `add_dereference`, and `track` are the key hooks used by call modeling and flood seeding in `escape.cc`.
- The formatting helpers expose analysis state in terms usable by diagnostics and debugger-oriented AST dump code.

## Risks
- The compact encoding scheme is subtle and externally visible. Any bit-layout change would break compatibility with stored/exported escape notes.
- Global node caches simplify identity but require careful reclamation and assume the underlying IR objects outlive the analysis.
- The header exposes many raw pointers and mutable structures directly, so implementation code has wide freedom but little type-level protection against misuse.
- `Level` semantics are nontrivial: `value_` and `suffix_value_` distinguish whole-object escape from copied-content escape, and incorrect use can misclassify stack versus heap decisions.

## Test/build signals
- Compile-time signal is strong because `escape.cc` exercises nearly every declaration here.
- Compatibility signal is especially important for the encoding enums and constants, since exported notes depend on their exact values.
- The comments around persistence and tags are themselves a maintenance signal: any change here should trigger scrutiny of import/export and escape-summary consumers.
