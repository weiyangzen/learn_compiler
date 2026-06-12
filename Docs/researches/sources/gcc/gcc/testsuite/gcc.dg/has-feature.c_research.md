# Research: sources/gcc/gcc/testsuite/gcc.dg/has-feature.c

## Purpose
Frontend feature-detection test that checks GCC handling of `__has_feature`-style probing and related preprocessing semantics.

## Important APIs/Data Structures
- The file is intentionally small; its important surface area is the reproducer tokens and directives around `__has_feature`, `endif`, `error`, `__has_extension`, `features`, `c_alignas`, `c_alignof`, `c_atomic`.

## Control Flow
The file is mostly directive- and declaration-driven with little standalone procedural logic. It uses 1 loop construct(s), 14 conditional construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do compile `, `dg-options "" `.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do compile `, `dg-options "" `.
- Size signal: 62 source line(s), 0 named function definition(s), 1 loop(s), 14 conditional(s).
