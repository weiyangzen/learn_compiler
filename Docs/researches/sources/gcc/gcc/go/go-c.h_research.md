# Research: sources/gcc/gcc/go/go-c.h

## Purpose
This header defines the C/C++ interface boundary between the Go frontend proper and GCC-specific support code. It aggregates callbacks implemented on each side and packages the arguments needed to construct the frontend's `Gogo` state.

## Important APIs/Data Structures
- Forward declarations: `class Linemap`, `class Backend`.
- Frontend-to-GCC hooks: `go_enable_dump`, `go_enable_optimize`, `go_add_search_path`, `go_create_gogo`, `go_parse_input_files`, `go_write_globals`.
- Struct `go_create_gogo_args`, bundling target sizes, package/import metadata, backend/linemap instances, runtime/debug options, and feature flags.
- GCC-to-frontend hooks: `go_preserve_from_gc`, `saw_errors`, `go_localize_identifier`, `go_field_alignment`, `go_imported_unsafe`, `go_write_export_data`, `go_read_export_data`, and `go_non_zero_struct`.

## Control Flow
The header itself has no logic; it standardizes the call graph. GCC-side startup code in `go-lang.cc` fills a `go_create_gogo_args` instance, obtains a `Backend` and `Linemap` from `go-gcc.h`, and passes everything into `go_create_gogo`. Later phases use the other declared functions to parse files, emit globals, preserve trees, read/write export data, and surface diagnostics.

## Dependencies
It depends on GCC's `tree`, `off_t`, `size_t`, and `int64_t` types being visible in includers. It also assumes the Go frontend defines the `Backend` and `Linemap` abstractions.

## Integration Points
This is the main handshake header for the gccgo frontend/backend split. `go-lang.cc`, `go-backend.cc`, and `go-gcc.cc` all rely on it, and the frontend proper must implement the matching symbols.

## Risks
The interface is broad and version-sensitive. Any mismatch between the header and the frontend proper will cause compile or link failures, and field-order or semantic drift in `go_create_gogo_args` can lead to subtle initialization bugs.

## Test/Build Signals
Build integration is the key signal: the gccgo frontend and GCC support objects must compile and link against the same contract. Startup and package-compilation tests exercise most of the struct fields and callbacks indirectly.
