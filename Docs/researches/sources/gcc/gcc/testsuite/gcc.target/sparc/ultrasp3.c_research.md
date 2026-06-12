# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/ultrasp3.c

## Purpose
This SPARC regression test captures an UltraSPARC-specific code-generation or runtime corner case and preserves the behavior that previously regressed on that microarchitecture family.

## Important APIs/Data Structures
Functions under test: `foo`, `bar`, `baz`, `main`. State carriers/global data: `unsigned long long c = a | b;`, `a = 0x8000000080000000LL;`, `b = 0x0000000180000001LL;`, `p = 0xffffffff;`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Key compiler options: `-mcpu=ultrasparc -mv8plus`.

## Integration Points
Harness mode: `run `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The main risk is overfitting to current backend output or target environment assumptions rather than a broader semantic guarantee.

## Test/Build Signals
No explicit final scan directives are present; behavior is validated by compilation or runtime execution. Primary build flags: `-mcpu=ultrasparc -mv8plus`.
