# Research: sources/gcc/gcc/rust/rust-linemap.cc

## Purpose
Implements the Rust frontend's GCC-backed `Linemap` abstraction, providing file-entry/file-exit tracking and human-readable source-location stringification.

## Important APIs/data structures
- `Linemap *Linemap::instance_`: singleton pointer storage.
- `void Linemap::start_file(const char*, unsigned)`: pushes line-map state for a new source file.
- `std::string Linemap::location_to_string(location_t)`: converts a location into `basename:line:column`.
- `void Linemap::stop()`: leaves the current line-map file context.
- `Linemap *rust_get_linemap()`: backend factory returning a new `Linemap`.

## Control flow
`start_file` closes any prior active file with `LC_LEAVE`, then opens a new entry with `LC_ENTER` and marks the object as in-file. `location_to_string` resolves a spelling location via `linemap_resolve_location`, rejects reserved/unknown locations, extracts file, line, and column, and prints only the basename to reduce clutter. `stop` emits a final `LC_LEAVE` and clears the active-file flag.

## Dependencies
- Includes `rust-linemap.h`.
- Uses GCC line-map globals and helpers: `line_table`, `linemap_add`, `linemap_resolve_location`, `LINEMAP_FILE`, `SOURCE_LINE`, `SOURCE_COLUMN`, `lbasename`, and location reservation constants.

## Integration points
- `Session::init()` acquires the singleton linemap through `rust_get_linemap()`.
- Diagnostics use `Linemap::location_to_string` for internal error text.
- Parsers/lexers pass this linemap around to map tokens and AST nodes to GCC `location_t` values.

## Risks
- `rust_get_linemap()` allocates a new `Linemap`; callers rely on the class-level singleton assertion to avoid multiple live instances.
- `stop()` assumes a file is active and unconditionally emits `LC_LEAVE`.
- Stringification intentionally strips directories, which is concise but can hide collisions between same-named source files from different paths.

## Test/build signals
- No direct selftests are embedded.
- Behavior is simple and deterministic, suitable for integration tests through diagnostics and parser location output.
