# Research: sources/gcc/gcc/testsuite/gcc.target/arm/tlscall.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: Test non-duplication of tlscall insn. It is an assemble-only probe for tlscall, keeping the source small so backend acceptance and emitted syntax are the primary signals.

## Important APIs/data structures
Locally defined entry points include `uuid__generate_time`. External hooks referenced by name include `foo`, `bar`. Named globals, arrays, or local data anchors include `FILE`, `has_init`, `state_fd`, `state_f`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable; the source contains 1 loop construct(s) to sweep tables, lanes, or vectors through the same primitive and 4 conditional branch point(s) for result checking or alternate code paths.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `fpic`. Build-time tuning is supplied with `"-O2 -fPIC -mtls-dialect=gnu2"`. Skip logic is present via `"FDPIC does not support gnu2 TLS dialect" { arm*-*-uclinuxfdpiceabi`, `"-mpure-code and -fPIC incompatible" { *-*-*`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `assemble`. `dg-options`: `"-O2 -fPIC -mtls-dialect=gnu2"`. `dg-require-effective-target`: `fpic`. `dg-skip-if`: `"FDPIC does not support gnu2 TLS dialect" { arm*-*-uclinuxfdpiceabi`, `"-mpure-code and -fPIC incompatible" { *-*-*`. Primary signal is successful compilation or assembly under the specified target and optimization options.
