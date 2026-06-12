# Research: sources/gcc/gcc/rust/rust-object-export.cc

## Purpose
Implements object-file export-data read/write support for the Rust frontend and provides a field-alignment helper shared with backend layout code.

## Important APIs/data structures
- Constants/macros:
  - `RUST_EXPORT_SEGMENT_NAME`
  - `RUST_EXPORT_SECTION_NAME`
  - `TARGET_AIX_OS`
- `bool saw_errors(void)`: reports whether GCC has logged errors or sorry diagnostics.
- `unsigned int rust_field_alignment(tree)`: computes field alignment in bytes with target hooks/macros applied.
- `void rust_write_export_data(const char*, unsigned int)`: writes metadata bytes into the designated object-file section.
- `const char *rust_read_export_data(int fd, off_t offset, char **pbuf, size_t *plen, int *perr)`: reads metadata bytes back from an object file or archive member.

## Control flow
`rust_write_export_data` lazily initializes a named section, switches to it, and emits the byte sequence with `assemble_string`.

`rust_read_export_data`:
1. Starts a `simple_object` read at the given file descriptor and offset.
2. Locates the `.rust_export` section.
3. Seeks to the section offset.
4. Allocates a buffer of section length.
5. Reads the contents and returns them via out-parameters.
6. Returns `NULL` on success or "not found", and an error string on actual failures.

Notably, failure to recognize the object format is intentionally treated as "no export data" rather than a hard error at this layer.

## Dependencies
- Uses GCC object and section infrastructure: `simple-object.h`, `output.h`, `common/common-target.h`, `stor-layout.h`, `tm_p.h`, and global error counters.
- Includes `rust-system.h` and standard GCC core headers.

## Integration points
- `rust-gcc.cc` calls `rust_field_alignment` when answering struct-field alignment queries.
- Metadata import/export code elsewhere in the frontend can persist Rust-specific crate metadata in object files via these functions.
- `saw_errors()` is declared extern and used by session management as a global "stop pipeline" signal.

## Risks
- The read path uses raw file descriptors, `lseek`, and `read`, so OS-level I/O issues are surfaced via string errors and `errno`.
- The API intentionally conflates some read problems with "no metadata found", which simplifies callers but can hide root causes.
- Section/segment naming assumptions must match platform object-file handling.

## Test/build signals
- No direct selftests are present.
- The functions expose concrete error strings for integration tests around metadata read/write behavior.
