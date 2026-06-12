# Research: sources/gcc/gcc/testsuite/gcc.target/tic6x/rotdi16-scan.c

## Purpose
This TIC6x test covers ABI, instruction selection, library-call avoidance, weak/long-call lowering, or floating-point codegen details specific to the TI C6x backend.

## Important APIs/Data Structures
Functions under test: `__attribute__`, `main`. Target intrinsics/macros: `_attribute__()`. State carriers/global data: `unsigned long long z = 0x012389ab4567cdefull;`. Headers or helper sources: `stdlib.h`.

## Control Flow
The test forms a 64-bit rotate-by-16 pattern using shifts and ors. The runtime variant checks the final numeric result in `main()`, while the scan variant isolates the expression in a noinline function and inspects the generated assembly for the packed rotate idiom.

## Dependencies
Source-level dependencies: `stdlib.h`. Effective-target requirements: `ti_c64xp`. Key compiler options: `-O2`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The main risk is overfitting to current backend output or target environment assumptions rather than a broader semantic guarantee.

## Test/Build Signals
Assembly must contain `dpackx`. Primary build flags: `-O2`. Target gating: `ti_c64xp`.
