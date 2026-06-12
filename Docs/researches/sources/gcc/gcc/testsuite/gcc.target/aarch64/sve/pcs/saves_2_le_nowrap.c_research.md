# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/saves_2_le_nowrap.c

## Purpose
This compile-only test checks caller-side preservation of incoming SVE state across direct and indirect calls to both standard PCS and `aarch64_vector_pcs` callees, with shrink-wrap disabled and little-endian code generation. It exists to ensure that a function holding an SVE argument saves the required callee-saved registers before making another call.

## Important APIs/data structures
local functions: calls_standard, calls_vpcs, calls_standard_ptr, calls_vpcs_ptr; attributes/macros affecting ABI: aarch64_vector_pcs.

## Control flow
The direct-call functions (`calls_standard`, `calls_vpcs`) accept an SVE argument and then call either a standard PCS callee or an `aarch64_vector_pcs` callee. The indirect-call variants (`calls_standard_ptr`, `calls_vpcs_ptr`) repeat the same preservation problem through `blr`. The expected bodies verify that GCC saves callee-saved SVE state before the nested call and restores it afterwards regardless of call style.

## Dependencies
attributes: aarch64_vector_pcs; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; function-body regexes are the primary oracle for prologue/epilogue or call-lowering shape.

## Risks
The risky area is prologue/epilogue generation around callee-saved SVE state, especially with shrink-wrap disabled. Bugs here can either waste stack space by over-saving or, worse, lose live z/p state across the function or nested calls.

## Test/build signals
`dg-do`: compile; `dg-options`: -O -mlittle-endian -fno-shrink-wrap -fno-stack-clash-protection -g; `dg-final` blocks: 1; `check-function-bodies`: 1; `scan-assembler*`: 0; `dg-error`: 0.
