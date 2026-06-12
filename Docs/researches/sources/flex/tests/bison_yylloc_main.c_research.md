# Research: sources/flex/tests/bison_yylloc_main.c

## Purpose
This is the executable driver for the reentrant Bison location test. It constructs a scanner instance, binds stdin, invokes the parser with the scanner handle, and then destroys the scanner.

## Important APIs / Data Structures
Important APIs are `testlex_init`, `testset_in`, `testparse(scanner)`, and `testlex_destroy`. The only significant data structure is the opaque `yyscan_t scanner`.

## Control Flow
`main` ignores arguments, initializes a scanner, points it at stdin, runs the parser with that scanner as a parameter, destroys the scanner, and returns success.

## Dependencies
It depends on the generated reentrant headers `bison_yylloc_parser.h` and `bison_yylloc_scanner.h`, plus the linked generated scanner/parser objects.

## Integration Points
The file is the bridge between standalone executable startup and the parse/lex pair. It specifically validates that the generated parser signature and generated scanner type agree on the same opaque scanner handle.

## Risks
Like the non-reentrant driver, it does not inspect parser status codes explicitly. It also assumes a single scanner lifetime for the whole parse, so it does not cover restart or nested-parse scenarios.

## Test / Build Signals
Successful compilation confirms header compatibility for reentrant mode. Runtime success is the parser consuming `bison_yylloc.txt` without assertion output and the scanner being destroyed cleanly.
