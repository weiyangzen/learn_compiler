# Research: sources/flex/tests/bison_yylloc.txt

## Purpose
This fixture drives the reentrant Bison location test. It mirrors `bison_nr.txt` so the test can focus on API style differences rather than on different input semantics.

## Important APIs / Data Structures
The file has no callable APIs. Its structure is four records of the form `NNNN: IDENT=ident`, suitable for scanners that emit location and semantic tokens separately.

## Control Flow
Each input line becomes one parser reduction in the companion grammar. The scanner assigns one value from scanner-maintained state and another from the textual prefix so the parser can compare them.

## Dependencies
This file is meaningful only when used with `bison_yylloc_scanner.l` and `bison_yylloc_parser.y`.

## Integration Points
It integrates with a reentrant scanner/parser pair where line numbers are passed through both `YYLTYPE` and scanner accessors. The input’s regular structure keeps the test focused on API plumbing.

## Risks
Like the non-reentrant fixture, it does not exercise malformed lines or error recovery. Because it duplicates another input shape, accidental divergence between the two fixtures may hide API-specific regressions.

## Test / Build Signals
Runtime success is exact stdout reconstruction and absence of line-number mismatch errors. Build value comes from supplying deterministic input for the reentrant location bridge.
