# Research: sources/flex/tests/include_by_reentrant.direct.l

## Purpose
This scanner tests nested include handling by spawning entirely new reentrant scanner instances for included files rather than switching buffers inside one scanner. It validates recursive scanner creation and destruction.

## Important APIs / Data Structures
Important interfaces are `%option reentrant`, `testlex_init`, `testset_in`, `testset_out`, `testlex`, `testlex_destroy`, and start condition `GET_FILENAME`. The global `error` flag captures failures.

## Control Flow
Normal text is echoed in `INITIAL`; an include directive transitions to `GET_FILENAME`. There a valid filename opens a `FILE *`, creates a fresh `yyscan_t scanner`, binds the file and stdout, runs `testlex(scanner)` recursively to completion, destroys that scanner, and returns to `INITIAL` in the caller. On EOF, the current `yyin` is closed and the scanner terminates.

## Dependencies
The file depends on the reentrant flex runtime, standard C I/O, and `config.h`.

## Integration Points
It integrates with the `include_by_reentrant.direct*.txt` chain and contrasts with the two non-reentrant include strategies by isolating each included file in its own scanner state.

## Risks
Recursively creating scanners is heavier than buffer switching and can hide resource leaks if destroy paths are wrong. The global `error` flag is shared across nested scanners, which is acceptable for the test but not thread-safe design.

## Test / Build Signals
Expected success is correct echoed include expansion order, clean recursive scanner teardown, and final `TEST RETURNING OK.`. Failures usually show up as file-open errors, malformed include diagnostics, or scanner-lifecycle crashes.
