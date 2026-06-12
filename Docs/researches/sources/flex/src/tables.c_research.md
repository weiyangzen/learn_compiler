# Research: sources/flex/src/tables.c

## Purpose
This file implements serialization of flex scanner tables into a compact binary format. It writes table headers and data records in network byte order, applies alignment padding, and can shrink integer widths before serialization to reduce storage size.

## Important APIs/Data Structures
- Writer and lifecycle APIs:
  - `yytbl_writer_init`
  - `yytbl_hdr_init`
  - `yytbl_data_init`
  - `yytbl_data_destroy`
- Serialization APIs:
  - `yytbl_hdr_fwrite`
  - `yytbl_data_fwrite`
  - `yytbl_writen`
  - `yytbl_write32`
  - `yytbl_write16`
  - `yytbl_write8`
- Compression helpers:
  - `yytbl_data_compress`
  - `min_int_size`
  - `yytbl_data_geti`
  - `yytbl_data_seti`
- Core structures from headers:
  - `struct yytbl_writer`
  - `struct yytbl_hdr`
  - `struct yytbl_data`

## Control Flow
1. `main.c` or table-generation code initializes a writer and header for an external tables file.
2. `yytbl_hdr_fwrite()` writes the header prelude, remembers the stream position of `th_ssize`, writes strings and padding, and validates the expected header length.
3. `yytbl_data_fwrite()` writes a table descriptor plus its flattened contents, choosing 8/16/32-bit write functions according to `td_flags`.
4. After each table payload, the writer adds 64-bit padding and patches the aggregate serialized-size field back into the header area.
5. `yytbl_data_compress()` can downsize a table’s stored integer width before writing by scanning for the largest absolute value.

## Dependencies
- Includes `flexdef.h` and `tables.h`.
- Uses shared table metadata helpers from `tables_shared.c`/`tables_shared.h`.
- Relies on networking byte-order helpers (`htonl`, `htons`) and generator diagnostics like `flex_die()`.

## Integration Points
- Implements the runtime half of the external tables feature controlled by `tablesext`, `tablesverify`, and related options.
- Consumes `struct yytbl_data` instances created from generated DFA/NFA tables elsewhere in the generator.
- Its binary format contract is shared with generated scanners through `tables_shared.h`.

## Risks
- `yytbl_data_destroy()` frees both `td->td_data` and `td` itself, which implies callers must only pass heap-allocated table objects and must not reuse stack-allocated descriptors after destruction.
- The backpatching logic for `th_ssize` depends on `fgetpos`/`fsetpos` and `total_written` accounting remaining perfectly synchronized.
- Size compression changes on-disk representation while preserving semantics; any mismatch between `td_flags` and actual payload width would corrupt deserialization.

## Test/Build Signals
- Tests exercising `--tables-file` and `--tables-verify` are the primary runtime signals.
- Cross-platform coverage matters because byte order, padding, and integer-width assumptions are explicit concerns in this format.
