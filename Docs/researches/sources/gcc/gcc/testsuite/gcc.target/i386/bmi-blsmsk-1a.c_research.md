# Research: sources/gcc/gcc/testsuite/gcc.target/i386/bmi-blsmsk-1a.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises code-generation check for `bmi_blsmsk_di`. It mostly acts as a thin wrapper around `bmi-blsmsk-1.c`, selecting vector widths or feature macros before reusing the shared body.

## Important APIs/Data Structures
The file relies mostly on plain scalar C expressions and DejaGnu directives rather than a large local API surface.

## Control Flow
Execution starts by defining feature-selection macros, then includes a shared `.c` testcase body one or more times so the same logic is compiled for multiple vector widths or feature combinations. For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Direct includes: `bmi-blsmsk-1.c`. Key compiler flags come from DejaGnu options such as `"-O2 -mbmi -fno-inline -dp"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Shared testcase bodies `bmi-blsmsk-1.c` let this file participate in a wider matrix without duplicating the core validation logic. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
The main brittleness is output coupling: small backend scheduling, register-allocation, or pretty-print changes can break the regex checks without changing semantics. Wrapper-style tests depend heavily on the included shared body; a behavior change there can invalidate many sibling wrappers at once. The chosen optimization flags are part of the contract, so backend or middle-end changes under different optimization assumptions may alter the expected result.

## Test/Build Signals
Mode: `compile { target { ! ia32`. Build flags: `"-O2 -mbmi -fno-inline -dp"`. Final validation hooks include `{ scan-assembler-times "bmi_blsmsk_di" 1`.
