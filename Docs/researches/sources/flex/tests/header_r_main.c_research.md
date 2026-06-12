# Research: sources/flex/tests/header_r_main.c

## Purpose
This file is the substantive consumer for the reentrant header-generation test. It attempts to call a broad cross-section of generated accessor and lifecycle APIs to ensure the emitted header is complete and warning-free.

## Important APIs / Data Structures
Important interfaces include `testlex_init`, `testset_in`, `testset_out`, `testset_extra`, `testget_in`, `testget_out`, `testget_lineno`, `testget_text`, `testget_extra`, `testlex`, and `testlex_destroy`. The core data structures are the opaque `yyscan_t scanner`, a `FILE *fp`, and a user extra pointer `char *extra`.

## Control Flow
`main` initializes a scanner, binds stdio, sets user extra data, and asserts that getter functions return the same stream pointers that were set. It then loops over `testlex(scanner)`, repeatedly retrieving current text and line number while also confirming that `testget_extra(scanner)` still points to the original `extra` string. Finally it destroys the scanner and prints `TEST RETURNING OK.`.

## Dependencies
It depends on `<assert.h>` and the generated header `header_r_scanner.h`, plus the linked reentrant scanner implementation.

## Integration Points
This is the main external validation point for the generated header. It exercises both lifecycle and accessor APIs that reentrant users are expected to call from ordinary C code.

## Risks
The loop stops quietly if `testget_extra(scanner)` changes unexpectedly, so some failures could surface only as missing later behavior rather than as an explicit assertion. The scanner itself is trivial, so line/text accessor coverage is shallow.

## Test / Build Signals
Compilation without warnings is a primary signal here. Runtime success requires getters/setters to interoperate correctly and the program to finish with the standard OK line.
