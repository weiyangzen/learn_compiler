# Research: sources/flex/tests/top_main.c

## Purpose
This companion program validates that the header generated from `top.l` exports a coherent reentrant scanner API. It compiles against `top.h`, invokes setters/getters, checks returned values, and runs a basic lex loop to smoke-test the interface.

## Important APIs/Data Structures
Important generated APIs are `testlex_init`, `testlex_destroy`, `testset_in`, `testset_out`, `testset_extra`, `testget_in`, `testget_out`, `testget_lineno`, `testget_text`, and `testget_extra`. The main runtime structure is `yyscan_t scanner`, plus a string `extra` used to verify extra-data roundtripping.

## Control Flow
`main()` initializes a scanner, binds stdin/stdout and extra data, asserts that getters return the expected stream pointers, then repeatedly calls `testlex(scanner)` while sampling line number, text, and extra data. It breaks only if extra data is corrupted, destroys the scanner, prints `TEST RETURNING OK.`, and exits zero.

## Dependencies
It depends entirely on the generated `top.h` and the scanner compiled from `top.l`. It also uses standard C `assert()` and stream facilities.

## Integration Points
This file is the consumer-side half of the `top` test. It turns generated declarations into compile-time and runtime validation, complementing the code-generation checks in `top.l`.

## Risks
The test checks interface availability and basic wiring, but not deep scanner semantics. If header prototypes remain present but behavior changes subtly, this program may still pass.

## Test/Build Signals
Key signals are warning-free compilation against `top.h`, successful stream and extra-data assertions, and final emission of `TEST RETURNING OK.`.
