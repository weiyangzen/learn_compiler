# Research: sources/flex/tests/string_nr.l

## Purpose
This file is the non-reentrant baseline for Flex's in-memory string and buffer scanning APIs. It checks that the classic scanner interface can tokenize strings, bounded byte arrays, and mutable buffers without relying on external files.

## Important APIs/Data Structures
Important APIs are `test_scan_string`, `test_scan_bytes`, `test_scan_buffer`, `test_delete_buffer`, `yy_delete_buffer`, and `testlex`. The generated scanner uses `yybuffer` as the buffer-handle type and standard globals instead of an explicit scanner object.

## Control Flow
The lexical rules are the same as the other string tests: whitespace is ignored, digits print `NUMBER`, words print `WORD`, other characters trigger an error, and EOF prints `<<EOF>>`. `main()` executes three buffer-loading scenarios sequentially and tears down the active buffer between runs.

## Dependencies
It depends on the default non-reentrant C backend, standard C library support, and `config.h`. It also depends on the generated scanner exposing both legacy-style `yy_delete_buffer` and prefixed buffer helpers.

## Integration Points
This scanner is compiled directly by the suite and runs self-contained. It complements `string_r.l` and `string_c99.l` by covering the non-reentrant API surface for the same behaviors.

## Risks
The mixed use of `yy_delete_buffer` and `test_delete_buffer` reflects an API-compatibility boundary that can regress subtly. Manual construction of the double-NUL buffer remains the primary correctness hazard.

## Test/Build Signals
Success is signaled by token output for all three cases followed by `TEST RETURNING OK.`. Any unsupported helper, malformed EOF handling, or buffer bug should show up during compile or runtime.
