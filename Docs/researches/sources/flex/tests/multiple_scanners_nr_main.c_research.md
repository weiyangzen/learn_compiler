# Research: sources/flex/tests/multiple_scanners_nr_main.c

## Purpose
This file is the integration harness for two prefixed non-reentrant C scanners. It validates that both generated modules can be linked together, assigned separate in-memory buffers, and advanced in an interleaved loop.

## Important APIs / Data Structures
Important interfaces are the generated headers `multiple_scanners_nr_1.h` and `multiple_scanners_nr_2.h`, buffer type `yybuffer`, globals `S1_out` / `S2_out`, `S1__scan_string`, `S2__scan_string`, `S1_lex`, `S2_lex`, and the paired buffer-deletion calls.

## Control Flow
`main` ignores arguments, points both scanners at stdout, creates one buffer from each input string, then alternates calls to `S1_lex()` and `S2_lex()` while either scanner remains active. After both reach EOF, it deletes both buffers and prints `TEST RETURNING OK.`.

## Dependencies
It depends on both generated scanner modules and their exported prefixed APIs.

## Integration Points
This is the central proof that prefixed non-reentrant scanners can coexist without global-symbol conflicts and can maintain separate active buffers.

## Risks
Because it does not inspect returned token values, the harness mainly checks coexistence and completion, not semantic correctness of each token stream.

## Test / Build Signals
Success requires both buffers to scan to completion without interference or linkage conflicts, followed by the final OK line.
