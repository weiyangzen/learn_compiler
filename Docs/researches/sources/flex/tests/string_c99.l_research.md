# Research: sources/flex/tests/string_c99.l

## Purpose
This scanner validates the C99-emitting Flex backend's in-memory scanning APIs. It exercises scanning from a NUL-terminated string, from a bounded byte slice, and from a caller-prepared mutable buffer with the required double-NUL terminator.

## Important APIs/Data Structures
The key generated APIs are `test_scan_string`, `test_scan_bytes`, `test_scan_buffer`, `test_delete_buffer`, `testlex_init`, `testlex`, and `testlex_destroy`. The lexer classifies tokens into numeric and alphabetic groups and uses `yybuffer` plus `yyscan_t` to manage reentrant scanning state.

## Control Flow
Rules ignore whitespace, print `NUMBER` for digit runs, print `WORD` for alphabetic runs, emit an error on other characters, and terminate explicitly on `<<EOF>>`. `main()` runs three scenarios in sequence, initializing a scanner, loading an in-memory source, lexing once to EOF, deleting the buffer, and destroying the scanner each time.

## Dependencies
It depends on the C99 backend selected by `%option emit="c99"`, on `config.h`, and on standard C library calls such as `malloc`, `strcpy`, and `strlen`. The test assumes the generated backend exposes the same buffer API shape as the reentrant C backend.

## Integration Points
This is a standalone scanner source compiled by the test build and run without an external `.txt` file. It integrates mainly with Flex's generated API surface rather than with wrapper-supplied stdin.

## Risks
The most fragile point is the caller-managed buffer contract for `test_scan_buffer`, especially the requirement for two trailing NUL bytes. Backend-specific codegen differences could also break one API variant while leaving the others intact.

## Test/Build Signals
Successful runs print labeled scenario headers, token summaries, `<<EOF>>`, and finally `TEST RETURNING OK.`. Build failures or runtime crashes usually indicate broken generated buffer APIs or incorrect backend support.
