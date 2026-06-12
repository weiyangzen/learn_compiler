# Research: sources/flex/tests/bison_yylval_main.c

## Purpose
This file is the minimal reentrant executable for the semantic-value Bison/Flex test. It exists to initialize the scanner, feed stdin to the parser, and dispose of scanner resources.

## Important APIs / Data Structures
Important APIs are `testlex_init`, `testset_in`, `testparse(scanner)`, and `testlex_destroy`. The only noteworthy runtime structure is the opaque `yyscan_t` scanner handle.

## Control Flow
`main` ignores command-line arguments, creates a scanner, points it at stdin, invokes the parser with that scanner, destroys the scanner, and exits `0`.

## Dependencies
It depends on the generated headers `bison_yylval_parser.h` and `bison_yylval_scanner.h`, plus linked generated objects.

## Integration Points
The file is the executable wrapper around the parser/scanner pair. It validates that scanner initialization and parser invocation use compatible reentrant signatures.

## Risks
The driver performs no explicit status checking and does not report partial parse failures unless the parser itself prints diagnostics. It also covers only the stdin path.

## Test / Build Signals
Compilation success confirms generated declarations line up. Runtime success is a clean parse of `bison_yylval.txt` with no crashes while moving semantic string values from scanner to parser.
