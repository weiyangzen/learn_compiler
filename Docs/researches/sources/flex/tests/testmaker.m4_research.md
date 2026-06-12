# Research: sources/flex/tests/testmaker.m4

## Purpose
This M4 template library provides backend-specific boilerplate for converting backend-neutral `*.rules` files into full scanner programs. It centralizes the differences between non-reentrant C, reentrant C, and experimental or hypothetical backends.

## Important APIs/Data Structures
The core abstractions are M4 macros such as `M4_TEST_PREAMBLE`, `M4_TEST_OPTIONS`, `M4_TEST_DO`, `M4_TEST_FAILMESSAGE`, `M4_TEST_ASSERT`, `M4_TEST_INCREMENT`, `M4_TEST_DECREMENT`, `M4_TEST_INITHOOK`, and `M4_TEST_POSTAMBLE`. Backend selection is controlled through `M4_TEST_BACKEND`, with optional feature toggles like `M4_TEST_TABLE_SERIALIZATION` and `M4_TEST_TABLE_VERIFICATION`.

## Control Flow
The file starts with default macro definitions, then uses `ifelse` blocks keyed on `M4_TEST_BACKEND` to redefine the macro set per backend. Each branch emits preamble code, failure/assert helpers, increment/decrement syntax, optional debug hooks, and a full test `main()` suited to that backend's scanner API.

## Dependencies
It depends on GNU M4 semantics, `testmaker.sh` as the driver, and rule files that expand these macros. Generated output also depends on Flex runtime APIs such as `yylex`, `yylex_init`, `yyset_in`, table loading helpers, and EOF constants appropriate to the backend.

## Integration Points
`testmaker.sh` concatenates backend definitions from this file with a chosen `*.rules` source to synthesize a buildable `.l` scanner. That makes this file a key build-generation integration layer for much of the Flex test matrix.

## Risks
Backend branches can drift out of sync, especially where reentrant and non-reentrant APIs differ only slightly. Because the output is multi-stage generated through M4 plus Flex, quoting and macro-expansion errors can be hard to diagnose.

## Test/Build Signals
Healthy behavior is indirect: generated `.l` files compile and their resulting executables print `TEST RETURNING OK.`. Breakage often appears as malformed generated source, missing backend API calls, or failed table-serialization paths.
