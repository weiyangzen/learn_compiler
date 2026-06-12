# Research: sources/flex/tests/string_r.l

## Purpose
This is the reentrant counterpart to `string_nr.l`, validating Flex's in-memory scanning helpers when all scanner operations are parameterized by `yyscan_t`. It checks parity between reentrant buffer APIs and the non-reentrant baseline.

## Important APIs/Data Structures
Key interfaces are `testlex_init`, `testlex_destroy`, `test_scan_string`, `test_scan_bytes`, `test_scan_buffer`, `test_delete_buffer`, and the reentrant `testlex(scanner)`. The runtime state is carried through `yyscan_t` and `yybuffer`.

## Control Flow
Rule behavior matches the other string tests: tokenize spaces, digits, and alphabetic words, fail on unrecognized characters, and print a message on EOF. `main()` allocates or prepares each input source, initializes a scanner for that scenario, scans to completion, destroys the buffer, and tears down the scanner before moving to the next scenario.

## Dependencies
It depends on `%option reentrant`, `config.h`, and the C runtime. The generated API must correctly bind buffer objects to the supplied scanner instance for all three loading methods.

## Integration Points
The file integrates into the test suite as a standalone generated program with no external input file. Its value is comparative: it should behave like `string_nr.l` while using the reentrant calling convention.

## Risks
Mis-threading the scanner handle through one helper is the central failure mode. As with the sibling tests, the manual buffer contract for `test_scan_buffer` is easy to violate if codegen or calling conventions change.

## Test/Build Signals
A passing run prints the scenario labels, token names, EOF markers, and `TEST RETURNING OK.`. Divergence from the non-reentrant test is a strong signal of API-generation regression.
