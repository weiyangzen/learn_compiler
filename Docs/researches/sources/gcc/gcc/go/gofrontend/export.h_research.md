# Research: sources/gcc/gcc/go/gofrontend/export.h

## Purpose

`export.h` declares the Go frontend's export-data writer interface. It defines the stable encoding identifiers for builtin types and export format versions, the `Export` coordinator that serializes package-level declarations, two concrete stream sinks for emitted bytes, and `Export_function_body`, a helper used to serialize function bodies into the export stream. The header is the contract between frontend semantic objects such as `Type`, `Named_object`, and `Package` and the implementation that writes gccgo export data.

## Important APIs and Data Structures

### Enumerations

- `Builtin_code` assigns fixed negative integer IDs to builtin Go types such as `int8`, `string`, `error`, and `any`. The comments explicitly mark these values as compatibility-sensitive because changing them would break previously generated export data.
- `Export_data_version` names supported on-disk/export-stream versions and aliases `EXPORT_FORMAT_CURRENT` to `EXPORT_FORMAT_V3`.

### `Export::Stream`

- `Export::Stream` is the byte-emission abstraction used by `Export`.
- Public helpers `write_string`, `write_c_string`, and `write_bytes` all funnel into the private `write_and_sum_bytes`, which both forwards bytes to `do_write` and updates a `Go_sha1_helper` checksum accumulator.
- `checksum()` returns the raw checksum bytes, and `write_checksum()` appends the checksum to the destination stream.
- `do_write(const char*, size_t)` is the only subclass hook, so all concrete stream targets inherit the checksum behavior automatically.

### `Export`

- `Export(Stream*)` and `~Export()` manage the export session around a caller-provided output sink.
- Static constants `magic_len`, `cur_magic`, `v1_magic`, `v2_magic`, and `checksum_len` define the framing required by the export format.
- `register_builtin_types(Gogo*)` and private `register_builtin_type(Gogo*, const char*, Builtin_code)` establish the builtin type table that later serialization depends on.
- `export_globals(...)` is the main top-level API. It accepts package identity, all known packages, explicit imports, import-init information, top-level bindings, and a set for marked inline functions.
- `record_type(Type*)`, `assign_type_indices(...)`, `type_index(const Type*)`, and `set_type_index(const Type*)` manage deduplicated type numbering.
- Writer helpers `write_name`, `write_type`, `write_type_to`, `write_escape`, `write_int`, and `write_unsigned` handle the primitive pieces of export encoding.
- Package helpers `package_index` and `unsafe_package_index` expose package-number lookup for callers and function-body writers.
- Private helpers `write_packages`, `write_imports`, `write_imported_init_fns`, `write_types`, and `write_type_definition` show that the implementation emits package metadata, import/init metadata, and type definitions as distinct phases.
- `Init_graph` is a `std::map<unsigned, std::set<unsigned> >` used to represent initialization ordering edges among imported init functions, with `add_init_graph_edge` and `populate_init_graph` constructing it.
- State fields show the main serialization context: `stream_`, `type_index_`, `packages_`, and opaque implementation storage `Export_impl* impl_`.

### Concrete stream implementations

- `Stream_to_section` writes bytes into a backend-managed named section via `Backend* backend_`.
- `Stream_to_string` accumulates the complete export stream in a `std::string` and exposes it through `string() const`.

### `Export_function_body`

- `Export_function_body` inherits `String_dump` and builds textual/binary function-body export fragments in `body_`.
- It delegates type references back to the owning `Export` instance via `write_type`.
- `type_context_` tracks the current type context to avoid redundant conversions during body serialization.
- Indentation management is explicit via `indent`, `increment_indent`, and `decrement_indent`.
- `record_temporary`, `temporary_index`, and `unnamed_label_index` assign stable numeric references to `Temporary_statement` and `Unnamed_label` nodes, stored in `temporary_indexes_` and `label_indexes_`.

## Control Flow

The visible control flow is declaration-level, but the intended sequence is clear from the API shape and comments:

1. A caller constructs a concrete `Export::Stream` implementation and passes it to `Export`.
2. Builtin types are registered with `register_builtin_types(Gogo*)`, ensuring stable predefined type codes are known before serializing user data.
3. `export_globals(...)` drives export generation for a package. Based on its arguments and helper declarations, it likely gathers exported bindings, records referenced types, assigns type indices, emits package/import metadata, serializes init-function dependency data, then writes type definitions and exported declarations.
4. When function bodies need export encoding, the implementation creates `Export_function_body`, appends body data incrementally, and uses `write_type_to` plus temporary/label indexing to maintain consistent references inside the serialized body.
5. All emitted bytes pass through `Export::Stream`, where checksum accumulation happens in lockstep with output.
6. At the end of the stream, a checksum string is written to finalize the export payload.

## Dependencies

- Direct include: `string-dump.h`, which provides the `String_dump` base class used by both `Export` and `Export_function_body`.
- Forward-declared frontend/compiler types: `Go_sha1_helper`, `Gogo`, `Named_object`, `Bindings`, `Type`, `Package`, `Import_init_set`, `Temporary_statement`, `Unnamed_label`, `Backend`, and `Export_impl`.
- Standard library containers used in the API and private state: `std::string`, `std::map`, `std::set`, and `std::vector`.
- Project container macros/types: `Unordered_set(...)` and `Unordered_map(...)`, which suggest custom compatibility wrappers around unordered containers.

## Integration Points

- Frontend semantic graph: `Bindings`, `Named_object`, `Type`, and `Package` provide the symbols and type objects that are exported.
- Package initialization logic: `Import_init_set` and `Init_graph` connect export data generation with imported package init ordering.
- Backend emission: `Stream_to_section` integrates with `Backend` to place export data in object-file sections.
- In-memory consumers/tests: `Stream_to_string` provides a non-backend path suitable for tests, intermediate processing, or tooling that needs the serialized bytes directly.
- Function export support: `Export_function_body` is intended to be passed through statement and expression serialization code, making this header central to any component that exports inlineable or serialized function bodies.

## Risks

- Compatibility risk is explicitly high around `Builtin_code` and the magic/version constants; changing them can invalidate old export data or break importers.
- The header exposes multiple numbering schemes: type indices, package indices, temporary IDs, and label IDs. Any mismatch between allocation order and reader expectations would corrupt cross-references in export data.
- `unsafe_package_index()` assumes the `unsafe` package is present among exported packages. That is a hidden precondition callers or implementation must satisfy.
- `Export_function_body::decrement_indent()` has no visible guard against underflowing indentation, so malformed serializer control flow could create negative indentation state.
- `Export_impl* impl_` hides essential state. Since the header does not reveal ownership semantics beyond raw pointers, implementation bugs around allocation or destruction could leak or invalidate export-session state.
- Because checksum generation is coupled to every write path through `write_and_sum_bytes`, any subclass or future helper that bypasses those wrappers would silently break checksum correctness.

## Test/Build Signals

- The header itself does not include tests or build rules, but `Stream_to_string` is a strong signal that the export pipeline is designed to be exercised without a full backend, which is useful for unit or golden-output tests.
- `Export_data_version` enumerates compatibility with multiple historic formats, implying importer/exporter regression tests should cover current and legacy version handling.
- The explicit checksum interface suggests that test coverage should validate both payload contents and final checksum bytes.
- The file is a declaration header with forward declarations only, so build coupling is intentionally reduced; consumers need the matching implementation file and the concrete definitions of the forward-declared frontend classes to link successfully.
