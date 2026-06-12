# Research: sources/flex/tests/yyextra_nr.l

## Purpose
This file is the reentrant C variant of the `yyextra` test despite the `_nr` naming inconsistency. It checks that extra scanner state can hold a growable user buffer and survive repeated reads through the reentrant API.

## Important APIs/Data Structures
It uses the same `struct Buffer` and `append_char()` design as `yyextra_c99.l`. The generated APIs are reentrant: `testlex_init`, `testset_in`, `testset_out`, `testset_extra`, `testget_extra`, `testlex(scanner)`, and `testlex_destroy(scanner)`, driven by `%option reentrant` and `%option extra-type="struct Buffer *"`.

## Control Flow
The lexer matches every character and appends it into the extra buffer. `main()` allocates the initial buffer, initializes a scanner, attaches the buffer through `testset_extra`, lexes stdin to EOF, reads the final buffer back, emits it byte-for-byte, frees storage, and destroys the scanner. Growth happens lazily in `append_char()` whenever `curr_len` reaches `max_len`.

## Dependencies
It depends on the reentrant Flex backend, `config.h`, C allocation APIs, and a runtime harness using `yyextra.txt` as the fidelity-check input. It also depends on correct generation of extra-data accessors under a prefixed API.

## Integration Points
This scanner complements `yyextra_c99.l` by covering the default reentrant C backend. It plugs into the same input fixture and likely the same diff-based comparison flow.

## Risks
The file naming could mislead automation or reviewers because the implementation is reentrant, not non-reentrant. As in the C99 variant, correctness hinges on exact byte preservation and buffer-growth bookkeeping.

## Test/Build Signals
Passing behavior is exact echo of input after storage through `yyextra`, with no crashes or memory corruption. Compilation also signals that the generated reentrant extra-data API is intact.
