# Research: sources/gcc/gcc/testsuite/gcc.dg/ucnid-13.c

## Purpose
This file is a universal-character-name and identifier-encoding regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on verify diagnostics for extended identifiers refer to UCNs (in the C locale). Miscellaneous diagnostics..

## Important APIs/data structures
Defined functions or entrypoints: `g`, `h`. Compiler attributes exercised: `\u00c0`, `deprecated`, `packed`. Important called APIs: `u00c1`, `asm`.

## Control flow
The primary definitions are `g`, `h`.

## Dependencies
External declarations or helpers: `void \u00c1 (void) __attribute__((deprecated))`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. Front-end or warning integration matters because the testcase asserts specific diagnostics or the absence of bogus ones. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test.

## Risks
The source encoding and identifier normalization rules are part of the regression surface, so locale or lexer changes can shift behavior. Attribute handling is significant here; changes around `\u00c0`, `deprecated`, `packed` could alter the result.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-options`: `"-std=gnu99 -Wpacked"`; `dg-warning`: `"'\\\\U000000c0' attribute directive ignored"`, `"'\\\\U000000c1' is deprecated"`, `"'\\\\U000000c2'"`; `dg-error`: `"undefined named operand '\\\\U000000c3'"`.
