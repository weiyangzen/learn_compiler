# Research: sources/gcc/gcc/go/go-backend.cc

## Purpose
This file provides the small set of backend-facing utility functions that the Go frontend proper needs from GCC outside the main `Backend` implementation. It covers error-state queries, field-alignment queries, `unsafe`-driven aliasing changes, and Go export-data serialization/deserialization.

## Important APIs/Data Structures
- `saw_errors()`: reports whether GCC has recorded errors or `sorry` diagnostics.
- `go_field_alignment(tree)`: returns effective field alignment in bytes, honoring GCC target hooks.
- `go_imported_unsafe()`: disables strict aliasing globally and notifies the backend option hooks.
- Export-data I/O: `go_write_export_data` and `go_read_export_data`.
- Internal static section handle in `go_write_export_data` and constants `GO_EXPORT_SEGMENT_NAME` / `GO_EXPORT_SECTION_NAME`.

## Control Flow
`saw_errors` is a direct query over `errorcount` and `sorrycount`. `go_field_alignment` reads `TYPE_ALIGN`, clamps with `BIGGEST_FIELD_ALIGNMENT`, applies `ADJUST_FIELD_ALIGN`, then converts bits to bytes. `go_imported_unsafe` mutates global optimization flags and calls `targetm.override_options_after_change()`. Export writing lazily acquires a section and appends bytes with `assemble_string`. Export reading opens the object via `simple_object_start_read`, finds `.go_export`, seeks to the section, allocates a buffer, reads the contents, and returns either data or a localized error string.

## Dependencies
The file depends on GCC middle-end globals and hooks (`errorcount`, `flag_strict_aliasing`, `optimization_default_node`, `targetm`, `targetm_common`), object-file helpers from `simple-object.h`, section APIs, and POSIX file I/O (`lseek`, `read`, `errno`).

## Integration Points
The prototypes are exported in `go-c.h` for use by the Go frontend proper and by `go-gcc.cc`'s backend wrapper. The export-data functions connect the Go frontend's package metadata pipeline with GCC object-file emission and archive/object-file reading.

## Risks
This code mixes compiler-global state mutation with file I/O. `go_imported_unsafe` changes optimization assumptions for the entire compilation, so calling it at the wrong time would affect unrelated code generation. `go_read_export_data` intentionally swallows some object-recognition failures, which is pragmatic but can hide lower-level I/O issues until later.

## Test/Build Signals
Compile signals come from close coupling to GCC section/object APIs. Runtime signals come from gccgo package import/export tests, archive reading tests, and unsafe-package cases that must visibly disable strict aliasing without destabilizing the rest of the compile.
