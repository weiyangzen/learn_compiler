# Research: sources/gcc/gcc/go/gofrontend/export.cc

## Purpose
`export.cc` serializes gccgo frontend declarations into package export data. It collects exported globals plus any extra references required by inlinable bodies, assigns stable type/package indices, writes import/init metadata, emits non-type declarations, and appends a checksum.

## Important APIs/data structures
- `Export` owns the export stream, package-index table, next type index, and hidden implementation object `Export_impl`.
- `Export_impl` contains `Type_refs`, a hash map from `Type*` to stable export indices using alias-aware hash/equality (`Type_hash_alias_identical`, `Type_alias_identical`).
- `Collect_export_references` is the key traversal helper. It grows the export set from inline-body references, records imported packages, and discovers reachable types and expression-only type uses.
- Ordering helpers `Sort_bindings`, `Sort_types`, `packages_compare`, and `import_compare` provide deterministic serialization order.
- Core entry point is `Export::export_globals`.
- Type-index helpers are `record_type`, `set_type_index`, `assign_type_indices`, `write_types`, `write_type_definition`, `type_index`, `write_type`, and `write_type_to`.
- Package/init serialization helpers are `write_packages`, `write_imports`, `add_init_graph_edge`, `populate_init_graph`, and `write_imported_init_fns`.
- Stream classes are `Export::Stream`, `Stream_to_section`, and `Stream_to_string`; checksum handling is built into `Stream`.
- `Export_function_body` assigns temporary and unnamed-label indices for serializing inline function bodies.

## Control flow
- `export_globals` first aborts if earlier compilation errors occurred.
- It seeds an `exports` set from top-level definitions/declarations that pass `should_export`, then adds all functions marked inline to a worklist.
- `Collect_export_references::expand_exports` traverses inline bodies, pulling in referenced globals/functions and indirect imports needed to make inline bodies self-contained.
- The resulting export set is copied into `sorted_exports` and deterministically sorted.
- The collector then runs `prepare_types` and `prepare_expressions` to record every type reachable from exported declarations and inline constant expressions.
- `assign_type_indices` gives exported types the first indices, then sorts all remaining referenced types and numbers them afterward.
- Serialization then proceeds in a fixed sequence: magic version, package header, prefix/pkgpath line, package remapping table, direct and indirect imports, init/init_graph metadata, the full type table, then every non-type exported object via `export_named_object`.
- Finally the stream checksum is finalized, hex-encoded, and appended as a trailing `checksum` line.

## Dependencies
- Depends on the frontend IR (`gogo.h`, `types.h`, `expressions.h`, `statements.h`) because export collection and object serialization walk real frontend nodes.
- Depends on `export.h` for class declarations and stream abstraction, `backend.h` for `Stream_to_section`, and `go-linemap.h`/`go-diagnostics.h` for diagnostics and locations.
- Uses `go-sha1.h` to compute the export-data checksum.
- Uses STL maps, sets, vectors, and sorting heavily to produce stable output.

## Integration points
- Exported escape summaries come from function parameter/receiver notes written through `Export::write_escape`; these notes are produced by `escape.cc`.
- Inline-body export collection depends on frontend traversal hooks and on `Function::export_for_inlining()` metadata set elsewhere in the compiler.
- The final byte stream is handed to the backend through `Backend::write_export_data`, so object-file section layout is backend-controlled.
- Import processing expects downstream readers to understand package indices, type indices, init graphs, and checksum/version headers exactly as emitted here.

## Risks
- Compatibility risk is high. The file maintains explicit version magic (`v1`, `v2`, `v3`) and packs multiple tables into a textual-but-binary-contract format.
- Correctness depends on deterministic ordering. Changes to sort rules for bindings, packages, or types can perturb export stability and package cache behavior.
- Type indexing is subtle because aliases are treated distinctly for export purposes while some backend naming paths ignore aliases; `Sort_types` contains fallback structural comparisons specifically to avoid collisions.
- Inline-export expansion can silently widen the export set, so regressions in reference discovery may surface only when downstream inlining or importing fails.
- Init-graph compatibility logic for legacy export data adds synthetic edges conservatively; mistakes here can affect package initialization order.

## Test/build signals
- Build signal is broad because this file depends on declaration export methods, type traversal, package metadata, and backend export-section writing.
- Runtime signal includes version/checksum generation, `go_assert` invariants for package/type indices, and deterministic sorted output requirements.
- Cross-package compilation is the real integration signal: imports, inlining, init ordering, and escape-note reuse all depend on the serialized format produced here.
