# Research: sources/gcc/gcc/rust/metadata/rust-extern-crate.cc

## Purpose
This file implements decoding of one imported Rust crate metadata payload. It reads the custom metadata framing written by the exporter, extracts the crate name and serialized metadata buffer, and optionally carries procedural macro registrations associated with the imported crate.

## Important APIs/data structures
- `Imports::ExternCrate` can be constructed from an `Import::Stream&` for metadata-backed crates or from an explicit crate name plus `std::vector<ProcMacro::Procmacro>` for proc-macro-only cases.
- `ok()` reports whether the underlying import stream has seen an error.
- `load(location_t)` performs parsing of the metadata framing.
- Accessors `get_crate_name()`, `get_metadata()`, and `get_proc_macros()` expose the decoded state.
- `string_to_int(...)` is the helper for parsing decimal field sizes with diagnostics.

## Control flow
- `load()` first requires the shared `kMagicHeader`, then peeks and advances over the 16-byte MD5 checksum.
- It requires the delimiter, then reads bytes until the next delimiter to build `crate_name`.
- It repeats the delimiter-terminated read for the metadata size field, converts that decimal string to `expected_buffer_length`, and then reads exactly that many bytes into `metadata_buffer`.
- It computes an MD5 of the recovered metadata, but checksum verification is currently commented out because the author notes encoding/decoding uncertainty.

## Dependencies
- Includes `rust-extern-crate.h`, diagnostics, `rust-export-metadata.h` for framing constants, and `md5.h`.
- Relies on the `Import::Stream` interface from the import subsystem.

## Integration points
- `rust-imports.cc` and higher-level crate import logic produce the `Import::Stream` consumed here.
- The metadata buffer returned by `get_metadata()` is intended for later parsing into imported items/types/macros in other frontend stages.
- Proc-macro vectors let this class act as a shared container for both metadata and macro import results.

## Risks
- Checksum verification is disabled, so corrupted metadata can pass through as long as framing still parses.
- `ok()` unconditionally dereferences `import_stream`; callers must not use it on the constructor variant that only carries macros unless they understand that precondition.
- The format reader assumes delimiter bytes cannot appear inside the crate-name and size fields, so writer/reader compatibility is strict.

## Test/build signals
- No local selftests are present.
- Runtime signals include successful crate-name extraction, size parsing, and absence of framing diagnostics when importing metadata emitted by the exporter.
