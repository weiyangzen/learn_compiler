# Research: sources/gcc/gcc/testsuite/gcc.target/vax/bbssi.c

## Purpose
This VAX target test checks that GCC maps a standard operation or atomic primitive onto the expected VAX instruction form.

## Important APIs/Data Structures
Functions under test: `try_atomic_flag_test_and_set`. State carriers/global data: `extern volatile atomic_flag guard;`. Headers or helper sources: `stdatomic.h`.

## Control Flow
The wrapper function performs exactly one atomic flag operation on a global `atomic_flag`. There is no local branching; the test relies on an assembly scan to confirm direct lowering to the specialized bit-branch instruction.

## Dependencies
Source-level dependencies: `stdatomic.h`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The main risk is overfitting to current backend output or target environment assumptions rather than a broader semantic guarantee.

## Test/Build Signals
Assembly must contain `\tjbssi \\\$0,guard,`.
