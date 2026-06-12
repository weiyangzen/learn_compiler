# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/ultrasp7.c

## Purpose
This SPARC regression test captures an UltraSPARC-specific code-generation or runtime corner case and preserves the behavior that previously regressed on that microarchitecture family.

## Important APIs/Data Structures
Functions under test: `__ieee754_pow`. Target intrinsics/macros: `_ieee754_pow()`. State carriers/global data: `static const double bp = 1.0, dp_l[] = { 0.0 };`, `int i = 0;`, `uz.d = s_h = s = u*v;`, `uz.lo = 0;`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Effective-target requirements: `fpic`. Key compiler options: `-O2 -mcpu=ultrasparc -fPIC`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The main risk is overfitting to current backend output or target environment assumptions rather than a broader semantic guarantee.

## Test/Build Signals
No explicit final scan directives are present; behavior is validated by compilation or runtime execution. Primary build flags: `-O2 -mcpu=ultrasparc -fPIC`. Target gating: `fpic`.
