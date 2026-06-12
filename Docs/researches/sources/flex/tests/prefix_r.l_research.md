# Research: sources/flex/tests/prefix_r.l

## Purpose
This scanner tests prefixed API emission in reentrant mode. It ensures that all commonly used getter, setter, lifecycle, and buffer-management functions adopt the requested `FOO` prefix.

## Important APIs / Data Structures
Important options are `%option reentrant` and `%option prefix="FOO"`. The dead code block references `FOO_create_buffer`, `FOO_scan_string`, `FOOrestart`, `FOOget_extra`, `FOOget_in`, `FOOget_leng`, `FOOget_out`, `FOOget_text`, `FOOlex`, `FOOlex_destroy`, `FOOlex_init`, `FOOset_extra`, `FOOset_in`, and `FOOset_out`.

## Control Flow
The scanner ignores actual input content. The lexical action exists mainly to host the dead branch that forces compilation of the prefixed API references. `main` initializes a `yyscan_t`, scans stdin, destroys the scanner, and prints `TEST RETURNING OK.`.

## Dependencies
It depends on `config.h` and generated reentrant flex support with prefixed symbol names.

## Integration Points
This file is the reentrant complement to `prefix_nr.l` and the C99 complement to `prefix_c99.l`. It is paired with `prefix.txt` for runtime execution.

## Risks
Most coverage is compile-time only. If a prefixed function compiles but behaves incorrectly at runtime, this test may not notice unless that function is part of the minimal `main` path.

## Test / Build Signals
The critical signal is successful compilation of the prefixed reentrant API surface and successful runtime init/scan/destroy of the `FOO` scanner.
