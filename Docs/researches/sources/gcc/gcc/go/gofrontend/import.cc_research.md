# Research: sources/gcc/gcc/go/gofrontend/import.cc

## Purpose

`import.cc` implements gccgo’s import-data discovery and parsing pipeline. It reads import configuration files, locates package artifacts on disk, extracts raw export data from plain files, object files, or archives, and parses that export stream into `Package`, `Type`, `Variable`, `Function`, and imported-init metadata attached to the shared `Gogo` IR. It also supports imported inline bodies and legacy export-data versions.

## Important APIs and Data Structures

### Search-path and importcfg handling

- The file owns a static `std::vector<std::string> search_path`.
- `go_add_search_path(const char* path)` is the C-linkage hook used by option processing to extend that search list.
- `Gogo::read_importcfg(const char* filename)` parses `importmap` and `packagefile` directives, trims Unicode whitespace with `Lex`, ignores comments/blank lines, and populates `Gogo::import_map_` and `Gogo::package_file_`.

### Package-file discovery

- `Import::open_package` is the main search routine. It distinguishes absolute/local imports from logical import paths, applies `relative_import_path` rewriting for `./` and `../` imports, consults the global `search_path`, and falls back to direct lookup.
- `Import::try_package_in_directory` opens a candidate, rejects directories, applies suffix probing via `try_suffixes`, and delegates to `find_export_data`.
- `Import::try_suffixes` probes `.gox`, `lib*.so`, `lib*.a`, and `.o` variations when the original name is absent.

### Export-data extraction

- `Import::find_export_data` first tries object-file extraction, then checks for bare export-data magic, then tries archive extraction.
- `Import::find_object_export_data` delegates object decoding to `go_read_export_data` and wraps successful buffers in `Stream_from_buffer`.

### `Import` constructor and session state

- `Import::Import(Stream*, Location)` initializes import-session state: `gogo_`, `stream_`, `package_`, `packages_`, type tables, builtin-type vector, and `version_`.
- Important state fields used in this file include:
  - `packages_`: package-index table for qualified identifiers.
  - `type_data_`, `type_pos_`, `type_offsets_`, and `types_`: deferred/lazy type parsing state.
  - `builtin_types_`: mapping from negative builtin codes to named builtin types.
  - `add_to_globals_`: whether a dot import should publish imported names directly into global scope.

### Import parser entry points

- `Package* Import::import(Gogo*, const std::string&, bool)` is the high-level parser. It recognizes export format versions, package identity, imports, init metadata, type tables, declarations, and checksums.
- `read_one_package`, `read_one_import`, and `read_one_indirect_import` register package metadata and populate `packages_` for later `<pN>` references.
- `read_import_init_fns` reads imported init-function lists and optional `init_graph` dependency edges.
- `read_types`, `parse_type`, `read_type`, `read_named_type`, and `type_for_index` implement the type table parser, including lazy resolution and legacy inline type syntax.
- `import_const`, `import_var`, and `import_func` materialize imported top-level declarations into `Package` bindings.
- `finalize_methods` runs a `Finalize_methods` pass over imported types once enough type information has arrived.

### Identifier, integer, and stream utilities

- `read_identifier`, `read_name`, `read`, `string_to_int`, and `read_escape` are the local parsing primitives.
- `read_qualified_identifier` is a shared helper for parsing `<pN>`-qualified names plus exported/hidden status.
- `Import::Stream` and `Stream_from_file` provide the low-level byte-stream abstraction used by this parser.
- `Import_function_body` provides an `Import_expression` implementation for deferred parsing of imported inline bodies, along with temporary and unnamed-label tables.

## Control Flow

1. Option parsing populates `search_path`; optional importcfg files populate `Gogo::import_map_` and `package_file_`.
2. When a package import is requested, `Import::open_package` rewrites relative imports when needed, searches configured directories, and resolves suffix fallbacks.
3. `try_package_in_directory` opens the file and calls `find_export_data`, which distinguishes object files, raw export streams, and archives.
4. An `Import` instance is constructed around the resulting `Stream`.
5. `Import::import` loops until EOF because one physical stream may contain export data for multiple input files.
6. For each unit, it:
   - validates the export-data magic and records `version_`,
   - reads `package` plus `pkgpath`/`prefix` metadata,
   - registers the imported package with `Gogo::add_imported_package`,
   - reads package tables, direct imports, indirect imports, and init metadata,
   - reads and indexes the type table when present,
   - parses declarations until `checksum`.
7. Type parsing is mixed eager/lazy:
   - exported types are parsed eagerly in `read_types` so names enter bindings early,
   - unexported or referenced-on-demand types are parsed lazily through `type_for_index`.
8. Imported functions may carry serialized bodies. `import_func` stores those bodies on the function declaration, and `Import_function_body` later parses them into IR on demand.
9. After the stream is consumed, `finalize_methods()` runs once over imported types to avoid finalizing partially loaded method sets too early.

## Dependencies

- Includes: `go-system.h`, `filenames.h`, `go-c.h`, `go-diagnostics.h`, `gogo.h`, `lex.h`, `types.h`, `export.h`, and `import.h`.
- Uses filesystem and POSIX APIs (`open`, `close`, `fstat`, `lseek`, `read`, `errno`, `stat`).
- Depends on many frontend semantic classes declared elsewhere: `Gogo`, `Package`, `Type`, `Named_type`, `Variable`, `Function`, `Named_constant`, `Escape_note`, `Node`, `Finalize_methods`, and `Linemap`.
- Calls external object-reader support via `go_read_export_data`.
- Uses `Lex` only for importcfg parsing, which is a notable boundary between file-format parsing and the lexer’s Unicode-space handling.

## Integration Points

- `gogo.h` is the primary integration target: package registration, dot-import publication, unsafe bindings, interface recording, type visibility, init ordering, and method finalization all go through `Gogo` and `Package`.
- `export.h` defines the magic strings, checksum length, builtin type codes, and version enum this parser consumes.
- `import-archive.cc` plugs into `find_export_data` for archive-backed imports.
- `types.h`, `Variable::import_var`, `Function::import_func`, `Named_constant::import_const`, and `Named_type::import_named_type` supply the declaration-specific parsers used once a token prefix identifies the declaration kind.
- Imported inline bodies integrate with later optimization/backend stages through `Function::set_imported_body` and `Import_function_body`.

## Risks

- The parser supports multiple historical export formats (`V1`, `V2`, `V3/current`) with version-specific syntax such as optional semicolons and old-style inline type definitions. Format changes must preserve these compatibility branches or imports will regress.
- `read_importcfg` performs custom Unicode trimming and directive parsing rather than using a standard parser, so malformed multibyte input can surface subtle edge cases.
- Type import is intentionally lazy and recursive. Bugs in `type_offsets_`, `types_`, or `type_for_index` can produce mismatched type identities or partially initialized named types.
- `import_func` must attach methods to possibly still-being-read receiver types without calling operations that assume fully converted types. The comments explicitly warn about this fragile state.
- Checksums are currently ignored after being syntactically consumed, so corruption that survives earlier parsing may go undetected at import time.
- Hidden/exported naming is encoded by string conventions such as `.<pkgpath>.<name>` and `<pN>` package references. Any mismatch with the exporter can silently bind the wrong symbol.

## Test/Build Signals

- The explicit suffix search order and relative-import-path cleanup logic need filesystem-based tests covering direct files, search-path resolution, `./`/`../` imports, missing files, and directories.
- Compatibility testing is clearly required for all supported export-data versions, especially around semicolon handling, legacy `type` syntax, and V1 init priorities.
- The comments around delayed `finalize_methods()` mention concrete historical issues (`#33013` and `#33219`), signaling that imported-type/method regressions have occurred before and deserve targeted regression tests.
- `Stream_from_string`, `Stream_from_buffer`, `Stream_from_file`, and `Import_function_body` provide testable seams for unit-style import parsing without requiring a full compiler driver.
- Because `find_export_data` may accept plain export streams, object files, or archives, build/test coverage should validate that all three container types converge on the same imported IR.
