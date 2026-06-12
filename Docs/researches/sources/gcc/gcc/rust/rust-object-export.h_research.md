# Research: sources/gcc/gcc/rust/rust-object-export.h

## Purpose
Declares the object-export support functions used by the Rust frontend to compute field alignment and read/write Rust metadata blobs in object files.

## Important APIs/data structures
- `unsigned int rust_field_alignment(tree t)`
- `const char *rust_read_export_data(int fd, off_t offset, char **pbuf, size_t *plen, int *perr)`
- `void rust_write_export_data(const char *bytes, unsigned int size)`

## Control flow
This header is declarative only. Callers either ask for alignment information or invoke the export-data read/write routines implemented in `rust-object-export.cc`.

## Dependencies
- Includes `rust-system.h`, which makes GCC `tree` and common system types available.

## Integration points
- Included by `rust-gcc.cc` for field alignment support.
- Intended for metadata import/export codepaths handling crate interface serialization.

## Risks
- The API exposes raw file-descriptor and out-parameter conventions, so callers must manage buffers and errno-style errors carefully.

## Test/build signals
- No tests are declared here.
- Link-time correctness depends on `rust-object-export.cc` providing all three symbols.
