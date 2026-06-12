# Research: sources/flex/tests/prefix_c99.l

## Purpose
This scanner verifies that the C99 backend honors a custom prefix and emits the expected prefixed API surface. The scanner body is trivial; the important work is the compile-time references to generated symbol names.

## Important APIs / Data Structures
Important options are `%option emit="c99"` and `%option prefix="FOO"`. Inside the dead `if (0)` block, the file references many generated APIs such as `FOO_create_buffer`, `FOO_scan_string`, `FOOrestart`, `FOOget_in`, `FOOlex`, `FOOset_in`, and `FOOset_out`. Runtime uses `FOOlex_init`, `FOOlex`, and `FOOlex_destroy`.

## Control Flow
The only lexical rule matches any character and enters a dead branch that type-checks prefixed API calls without executing them. `main` initializes a `yyscan_t`, runs the scanner, destroys it, and prints `TEST RETURNING OK.`.

## Dependencies
It depends on `config.h`, the C99 flex backend, and generated reentrant-style scanner support for `yyscanner`.

## Integration Points
This file is an API-shape test for prefixed C99 generation. It pairs with `prefix.txt` merely to drive execution through a normal scan.

## Risks
Several candidate calls are commented out because the C99 backend omits unused support more aggressively. That means the test intentionally does not cover every possible prefixed symbol.

## Test / Build Signals
The main signals are successful compilation of the prefixed symbol references and successful runtime initialization/teardown of the prefixed scanner with the final OK message.
