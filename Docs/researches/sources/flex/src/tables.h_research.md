# Research: sources/flex/src/tables.h

## Purpose
This header declares the public serialization API for flex’s external table format and exposes the shared global switches controlling whether normal C tables, external binary tables, or verification paths are emitted.

## Important APIs/Data Structures
- Writer structure:
  - `struct yytbl_writer`
- Exported globals:
  - `tablesext`
  - `tablesverify`
  - `gentables`
  - `tablesfilename`
  - `tablesname`
  - `tableswr`
- Public functions:
  - `yytbl_writer_init`
  - `yytbl_hdr_init`
  - `yytbl_data_init`
  - `yytbl_data_destroy`
  - `yytbl_hdr_fwrite`
  - `yytbl_data_fwrite`
  - `yytbl_data_compress`

## Control Flow
1. CLI and `%option` handling populate the global table flags and filenames.
2. Generator code includes this header to decide whether to emit regular C arrays, serialized tables, or verification hooks.
3. Table serialization callers construct headers/data blocks and pass them through the declared APIs.

## Dependencies
- Includes `tables_shared.h`.
- Used by `main.c`, `tables.c`, and other generator modules that emit or validate tables.

## Integration Points
- This is the interface boundary between core code generation and serialized-table output.
- The globals declared here are set from option handling in `main.c` and `scan.l`.

## Risks
- The file exposes mutable globals rather than encapsulated configuration, so feature interactions remain process-global.
- Because the header is used from both generator code and possibly generated-table support code, drift from `tables_shared.h` would be expensive.

## Test/Build Signals
- Compile-time signal is strong because serialization callers depend on these declarations directly.
- Runtime signal comes from the same `--tables-file` and verification tests that exercise `tables.c`.
