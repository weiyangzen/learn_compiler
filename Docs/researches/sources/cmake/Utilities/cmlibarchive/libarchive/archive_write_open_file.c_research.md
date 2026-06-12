# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_open_file.c

## Purpose
This file adapts a C `FILE *` stream into libarchive’s write callback model.

## Important APIs/Data Structures
- `struct write_FILE_data { FILE *f; }`: wrapper around the caller-supplied stdio stream.
- `archive_write_open_FILE(struct archive *a, FILE *f)`: public entry point.
- Callbacks: `file_open`, `file_write`, `file_free`.

## Control Flow
- `archive_write_open_FILE` allocates wrapper state and binds it through `archive_write_open2`.
- `file_open` is a no-op because the caller already opened and configured the `FILE *`.
- `file_write` uses `fwrite` for the entire requested length and reports a write error if short.
- `file_free` only frees wrapper state and leaves stream lifetime to the caller.

## Dependencies
- Standard C I/O: `FILE`, `fwrite`.
- Libarchive callback registration: `archive_write_open2`, `archive_set_error`.

## Integration Points
- This transport is useful when callers are already structured around stdio instead of descriptors or filenames.
- It fits beneath whichever format and filter stack the archive object already has installed.

## Risks
- Unlike the fd adapter, it does not derive skip-file protection or output block policy from the underlying file object.
- A short `fwrite` is treated as a generic write failure; callers do not get finer-grained stdio error context.

## Test/Build Signals
- Behavior is simple and mostly portable; meaningful tests should cover buffered stdio sinks, error propagation from custom/closed streams, and callback lifetime without closing the `FILE *`.
