# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/arch-diagnostics-2.c

## Purpose
This negative compiler-driver test validates AArch64 `-march` option diagnostics. The source body is irrelevant; the real point is that GCC rejects an invalid architecture string and emits the expected error wording.

## Important APIs/Data Structures
The only function is a trivial `f` placeholder so the file can be compiled. There are no data structures or runtime APIs involved. Locally visible functions: `f`.

## Control Flow
Compilation should fail before code generation matters. DejaGnu matches the expected error text attached to the file preamble.

## Dependencies
The dependency is purely on option parsing for AArch64 target flags. No headers or helper templates are used. DejaGnu target filters make the test architecture-sensitive.

## Integration Points
This integrates with GCC's target-option validation layer rather than the backend proper.

## Risks
It is highly sensitive to diagnostic wording changes and to any decision to accept or normalize the previously invalid option string.

## Test/Build Signals
Target/options gates: `/* { dg-options "-O2 -march=+dummy" } */`. Expected diagnostics: `/* { dg-error "missing" "" {target "aarch64*-*-*" } 0 } */`.
