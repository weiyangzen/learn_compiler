# Research: sources/gcc/gcc/testsuite/gcc.dg/typeof-2.c

## Purpose
This file is a GNU C `typeof` regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on test qualifier preservation of typeof and discarded for __auto_type..

## Important APIs/data structures
Defined functions or entrypoints: `f`, `g`. Important called APIs: `__typeof`.

## Control flow
The primary definitions are `f`, `g`.

## Dependencies
External declarations or helpers: `int i`, `int * p`, `int _Atomic const ci`, `__typeof (ci) ci`, `int _Atomic volatile vi`, `__typeof (vi) vi`, `int * _Atomic restrict ri`, `__typeof (ri) ri`, `int const j`, `int volatile k`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test.

## Risks
Volatile state appears in the source, so over-aggressive optimization could erase required side effects.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-options`: `"-std=c11"`.
