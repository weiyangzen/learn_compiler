# Research: sources/gcc/gcc/go/gofrontend/import.h

## Purpose

`import.h` declares the importer-side API and parsing abstractions for gccgo export data. It defines the `Import_expression` interface shared by top-level import parsing and deferred imported-function-body parsing, the `Import` coordinator that reads export streams into frontend IR, the family of concrete `Import::Stream` sources, and `Import_function_body`, which turns serialized inline function bodies back into statements and expressions.

## Important APIs and Data Structures

### `Import_expression`

- `Import_expression` is the unifying parser interface for two contexts that consume exported expressions: top-level import parsing and imported function-body parsing.
- It exposes byte/identifier/type reading (`peek_char`, `get_char`, `match_c_string`, `require_c_string`, `advance`, `read_identifier`, `read_type`), package lookup (`max_package_index`, `package_at_index`), location reporting, version queries, and optional access to an `Import_function_body` through `ifb()`.
- The key design choice is that expression parsers can stay generic even though the underlying source may be an `Import` stream or a deferred function-body buffer.

### `Import::Stream`

- `Import::Stream` is the byte-source abstraction used by `Import`.
- Public helpers include `set_pos`, `saw_error`, `set_saw_error`, `peek_char`, `peek`, `get_char`, `at_eof`, `match_c_string`, `match_bytes`, `require_c_string`, `require_bytes`, `advance`, and `pos`.
- Subclasses only implement `do_peek` and `do_advance`; checksum/version/error behavior remains centralized in the shared base.
- `pos_` is tracked separately from subclass state so error messages refer to the logical import-stream position.

### `Import`

- `Import` inherits `Import_expression`, meaning top-level import parsing can directly satisfy the generic expression parser contract.
- Static file-discovery APIs: `open_package`, `try_package_in_directory`, `try_suffixes`, `find_export_data`, `find_object_export_data`, `is_archive_magic`, and `find_archive_export_data`.
- Parsing/session APIs: constructor, `register_builtin_types`, `import`, `read`, `read_identifier`, `read_name`, `read_type`, `type_for_index`, `read_escape`, `clear_stream`, and static `read_qualified_identifier`.
- Declaration readers: `read_one_package`, `read_one_import`, `read_one_indirect_import`, `read_import_init_fns`, `read_types`, `import_const`, `import_type`, `import_var`, `import_func`, `parse_type`, `read_named_type`, and `finalize_methods`.
- State fields make the parser model explicit:
  - `stream_` and `location_` identify the current input and import site.
  - `package_` and `add_to_globals_` track the active imported package and dot-import behavior.
  - `packages_` maps export-data package indices to `Package*`.
  - `type_data_`, `type_pos_`, `type_offsets_`, `builtin_types_`, and `types_` implement indexed type decoding.
  - `version_` tracks the export-data format currently being parsed.

### Concrete stream types

- `Stream_from_string` reads from an owned `std::string`.
- `Stream_from_buffer` reads from a `malloc`-allocated buffer and frees it in the destructor.
- `Stream_from_file` reads from an open file descriptor and caches lookahead bytes in `data_`.
- `Stream_from_string_ref` reads a bounded slice of an external `std::string` without copying it, which is used for deferred type parsing out of `type_data_`.

### `Import_function_body`

- `Import_function_body` is the expression/body parser for imported inline functions.
- It stores `Gogo*`, owning `Import*`, the `Named_object*` for the function declaration, a reference to the serialized body string, the current offset, a stack of nested `Block*`, indentation level, temporaries, unnamed labels, and a local `saw_error_` flag.
- Public helpers such as `begin_block`, `finish_block`, `record_temporary`, `temporary_statement`, and `unnamed_label` show that imported function bodies are reconstructed incrementally and may refer to earlier temporaries or labels by numeric index.
- It reuses package-index and version information from the parent `Import` object instead of duplicating package/type tables.

## Control Flow

1. A caller first acquires an `Import::Stream` via the static discovery functions.
2. `Import` is constructed around that stream and used as the top-level export-data parser.
3. During top-level import parsing, `Import` uses its `Import_expression` methods directly to read identifiers, types, and qualified names.
4. When exported declarations contain type references, `Import` resolves them via indexed type tables (`type_offsets_`, `types_`, `builtin_types_`), optionally switching to `Stream_from_string_ref` slices for deferred type definitions.
5. When an imported function declaration contains serialized inline body text, that body is not parsed immediately into statements. Instead, later code creates an `Import_function_body` around the stored string.
6. Statement and expression import code can then target the abstract `Import_expression` interface and work in both contexts: top-level import data or imported function bodies.

## Dependencies

- Includes: `export.h` and `go-linemap.h`.
- Forward declarations reveal dependencies on `Gogo`, `Block`, `Package`, `Type`, `Named_object`, `Named_type`, `Expression`, `Import_function_body`, `Temporary_statement`, `Unnamed_label`, and `Finalize_methods`.
- The header uses standard library `std::string`, `std::vector`, and pairs, plus raw file descriptors for `Stream_from_file`.
- The API is tightly coupled to export-format details through `Export_data_version` and to semantic reconstruction through `Type*`, `Package*`, and `Named_object*`.

## Integration Points

- `import.cc` provides the implementations for nearly all declarations in this header.
- `import-archive.cc` depends on the `Import::Stream` abstraction and archive-discovery statics declared here.
- Expression and statement importers elsewhere in the frontend integrate through `Import_expression`, which is the whole point of abstracting over top-level streams versus inline function bodies.
- `export.h` is the protocol partner: the importer’s version enums, builtin type codes, and stream expectations must match the exporter’s encoding.
- `gogo.h` types such as `Gogo`, `Package`, and `Block` are the semantic targets produced by import parsing.

## Risks

- `Import_expression` is intentionally minimal but cross-cutting. Any change to its contract can break both declaration import and inline-body import in non-obvious ways.
- `Stream_from_string_ref` holds a reference to external storage; callers must keep the referenced string alive for the stream lifetime, or imports will read invalid memory.
- `Stream_from_buffer` assumes ownership of a `malloc`-allocated buffer and frees it with `free`, so allocation provenance must match exactly.
- `Import_function_body` maintains its own offset, indentation, block stack, temporary table, and label table; malformed body data can desynchronize these structures even if the outer `Import` object remains valid.
- The header exposes many raw pointers and mutable vectors with little ownership documentation, so implementation changes must preserve lifetime assumptions across deferred parsing paths.

## Test/Build Signals

- The distinct stream implementations are natural unit-test seams: string-backed, buffer-backed, file-backed, and slice-backed import paths can all be exercised independently.
- `Import_expression` is a strong signal that common expression/body import logic should be tested against both concrete implementations (`Import` and `Import_function_body`) to avoid divergence.
- `Stream_from_string_ref` and deferred type/body parsing imply regression tests should cover lifetime-sensitive cases, lazy type parsing, and imported inline bodies that reference deferred types.
- Because this is a declaration header, build breaks will usually surface as signature mismatches between importer clients (`import.cc`, archive support, and expression/body parsers) rather than standalone compilation errors.
