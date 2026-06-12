# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/sparc-ret-3.c

## Purpose
This target test captures a GCC backend contract for the listed source file and documents what the DejaGnu harness is expected to validate.

## Important APIs/Data Structures
Functions under test: `crypto_shash_descsize`, `bug`. Target intrinsics/macros: `_attribute__()`. State carriers/global data: `shash->tfm = tfm;`, `shash->flags = 0;`, `*ctx = crc;`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Effective-target requirements: `ilp32`. Key compiler options: `-mcpu=ultrasparc -O`. Harness skips/guards: `no register windows`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The main risk is overfitting to current backend output or target environment assumptions rather than a broader semantic guarantee.

## Test/Build Signals
Assembly must contain `ld\[ \t\]*\\\[%\[a-z0-9\]*\\+\[0-9\]*\\\], %i0\n\[^\n\]*return\[ \t\]*%i7\\+8`. Primary build flags: `-mcpu=ultrasparc -O`. Target gating: `ilp32`.
