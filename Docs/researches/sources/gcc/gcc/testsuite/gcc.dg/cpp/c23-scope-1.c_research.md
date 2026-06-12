# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c23-scope-1.c

## Purpose
This test checks C23 handling of the `::` preprocessing token and token pasting around colon tokens. Its main goal is to verify that `:` pasted with `:` forms a valid preprocessing token, while `::` pasted with `>` is rejected as invalid.

## Important APIs/Data Structures
The core API here is the macro `CONCAT(x, y) x ## y`, which invokes the preprocessor's token-pasting operator. DejaGnu drives the test with `dg-do preprocess`, `dg-options "-std=c23 -pedantic-errors"`, and a single `dg-error` attached to the invalid paste case.

## Control Flow
There is no runtime path. The first macro expansion `CONCAT (:, :)` asks the preprocessor to combine two colon tokens and accept the resulting token stream. The second expansion `CONCAT (::, >)` tries to form `::>` and is annotated to require an error saying the paste does not yield a valid preprocessing token.

## Dependencies
The file depends only on GCC's preprocessor implementation of tokenization and `##` semantics under C23, plus the DejaGnu harness. It is self-contained and includes no headers.

## Integration Points
This test sits at the lexical boundary where new token categories affect macro expansion. It confirms that the introduction of `::` as a token is wired into paste validation logic, not just ordinary scanning of source text.

## Risks
The test is small but semantically narrow, so it may miss broader regressions in `::` handling outside token pasting. It is also sensitive to diagnostic wording for invalid pasted tokens.

## Test/Build Signals
Success means preprocess-only execution accepts `CONCAT(:, :)` and emits the annotated error for `CONCAT(::, >)` under `-std=c23 -pedantic-errors`. Any rejection of the first case or acceptance of the second would indicate a tokenization regression.
