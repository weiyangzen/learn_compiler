# Research: sources/flex/tests/prefix_nr.l

## Purpose
This is the non-reentrant prefix test. It checks that classic flex globals and helper functions are renamed consistently under `%option prefix="FOO"`.

## Important APIs / Data Structures
Important APIs referenced in the dead code block include `FOO_create_buffer`, `FOO_delete_buffer`, `FOO_scan_buffer`, `FOO_scan_string`, `FOO_switch_to_buffer`, and `FOOlex`. The file also explicitly references classic globals `yyin`, `yyout`, `yyleng`, and `yytext` to ensure they remain available in the expected non-reentrant form.

## Control Flow
The scanner matches any character and enters a dead `if (0)` branch that type-checks the prefixed API and classic globals. `main` sets `yyin` and `yyout`, runs `FOOlex()`, and prints `TEST RETURNING OK.`.

## Dependencies
It depends on `config.h` and the classic non-reentrant flex backend with prefix support.

## Integration Points
This file verifies symbol renaming in the classic API style, complementing the reentrant and C99 prefix tests. `prefix.txt` supplies a trivial runtime payload.

## Risks
Because many checks are compile-time only, runtime cannot reveal mismatches in dormant functions. The reliance on classic globals also means the test is specific to non-reentrant generation.

## Test / Build Signals
Passing signals are successful compilation of the prefixed symbol references and normal execution of `FOOlex()` to EOF with the final OK line.
