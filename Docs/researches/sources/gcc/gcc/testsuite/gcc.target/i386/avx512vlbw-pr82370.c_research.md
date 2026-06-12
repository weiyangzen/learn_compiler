# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vlbw-pr82370.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises PR regression test for target/82370. It mostly acts as a thin wrapper around `avx-pr82370.c`, selecting vector widths or feature macros before reusing the shared body.

## Important APIs/Data Structures
The file relies mostly on plain scalar C expressions and DejaGnu directives rather than a large local API surface.

## Control Flow
Execution starts by defining feature-selection macros, then includes a shared `.c` testcase body one or more times so the same logic is compiled for multiple vector widths or feature combinations. For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Direct includes: `avx-pr82370.c`. Key compiler flags come from DejaGnu options such as `"-O2 -mavx512vl -mavx512bw -masm=att"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Shared testcase bodies `avx-pr82370.c` let this file participate in a wider matrix without duplicating the core validation logic. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
The main brittleness is output coupling: small backend scheduling, register-allocation, or pretty-print changes can break the regex checks without changing semantics. Wrapper-style tests depend heavily on the included shared body; a behavior change there can invalidate many sibling wrappers at once.

## Test/Build Signals
Mode: `compile`. Build flags: `"-O2 -mavx512vl -mavx512bw -masm=att"`. Final validation hooks include `{ scan-assembler-times "vps\[lr]\[la]\[dwq]\[ \t]\+\\\$\[357], %\[xyz]mm\[0-9]\+, %\[xyz]mm\[0-9]\+" 0`, `{ scan-assembler-times "vpslld\[ \t]\+\\\$7, \\(%\[a-z0-9,]*\\), %xmm\[0-9]\+" 1`, `{ scan-assembler-times "vpsllq\[ \t]\+\\\$7, \\(%\[a-z0-9,]*\\), %xmm\[0-9]\+" 1`, and `{ scan-assembler-times "vpsllw\[ \t]\+\\\$7, \\(%\[a-z0-9,]*\\), %xmm\[0-9]\+" 1`.
