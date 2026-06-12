# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c23-scope-2.c

## Purpose
This test validates the formatting of preprocessed output when adjacent colon tokens must not be merged into the C23 `::` token. It ensures GCC inserts a separating space in emitted preprocessor output so text that originated as two `:` tokens remains recoverable as `: :`.

## Important APIs/Data Structures
The file uses two simple macros, `COLON()` and `TEST()`, plus DejaGnu directives `dg-do preprocess`, `dg-options "-std=c23 -pedantic-errors -P"`, and a `dg-final { scan-file ... }` assertion. The `-P` option matters because it suppresses line markers, making the output easier to match exactly.

## Control Flow
The source expands `TEST()COLON()COLON()TEST()` into adjacent tokens. The crucial behavior is not whether preprocessing succeeds, but what text lands in the generated `.i` file. The trailing `dg-final` directive scans `c23-scope-2.i` for the exact string `ABC: :ABC`, which proves the preprocessor inserted whitespace between the two colon tokens.

## Dependencies
The test depends on GCC's macro expander, preprocessed-output printer, and the DejaGnu `scan-file` postprocessing check. It has no header or source dependencies.

## Integration Points
This file exercises the integration between tokenization and pretty-printing of preprocessed output. It is specifically guarding against an output regression where two separate `:` tokens could be serialized as `::`, changing lexical meaning for downstream consumers of the `.i` file.

## Risks
The test relies on exact output spelling, so cosmetic changes in the preprocessor printer could affect it. It also only covers one adjacency pattern, leaving other whitespace-sensitive `::` edge cases to separate tests.

## Test/Build Signals
Passing behavior is a successful preprocess-only run and a final scan of `c23-scope-2.i` finding `ABC: :ABC`. Failure to emit the space or unexpected extra formatting would cause the `dg-final` check to fail.
