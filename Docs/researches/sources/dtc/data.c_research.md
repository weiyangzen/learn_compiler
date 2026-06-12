# Research: sources/dtc/data.c

## Purpose
Implements the mutable byte-buffer and marker machinery that dtc uses to represent property payloads, binary includes, typed arrays, labels, and phandle/path fixup locations.

## Important APIs/Data Structures
- `struct data` stores `len`, allocated bytes `val`, and a linked list of `struct marker`.
- `data_grow_for()`, `data_append_data()`, `data_append_integer()`, `data_append_zeroes()`, and `data_append_align()` provide buffer-building primitives.
- `data_copy_escape_string()` and `data_copy_file()` import escaped text and file contents.
- `data_merge()`, `data_insert_at_marker()`, and `data_insert_data()` combine or splice buffers while keeping marker offsets coherent.
- `alloc_marker()` and `data_add_marker()` create marker metadata for labels, phandle refs, paths, and typed-array boundaries.

## Control Flow
- Most functions follow a pure-transform style: accept a `struct data`, return the updated value, and adjust marker offsets when bytes are inserted or merged.
- File-copy paths loop chunkwise until EOF or `maxlen`, aborting on read errors or overflow.
- Integer appenders encode values in FDT endianness based on target bit width.

## Dependencies
- Depends on core definitions from `dtc.h`, especially marker enums and libfdt endian helpers.
- Uses shared allocation and fatal-error helpers such as `xmalloc`, `xrealloc`, and `die`.

## Integration Points
- The parser (`dtc-parser.y`) uses these functions to build property values from strings, arrays, byte strings, and `/incbin/`.
- Validation/fixup code in `checks.c` later relies on the preserved markers to rewrite phandles and paths.

## Risks
- Marker-offset correctness is essential; any insertion bug corrupts later fixups silently.
- `data_grow_for()` grows from `xlen` upward rather than from current allocation metadata, so correctness depends on callers always passing a buffer whose allocated size is at least `len`.
- The API passes `struct data` by value, which is convenient but makes ownership subtle around merges and frees.

## Test/Build Signals
- Built into the main `dtc` binary via `Makefile.dtc`.
- Its behavior is indirectly exercised by any parser, fixup, or output path that constructs property values.
