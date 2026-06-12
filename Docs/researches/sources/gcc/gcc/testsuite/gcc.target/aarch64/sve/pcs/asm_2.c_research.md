# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/asm_2.c

## Purpose
This wrapper reruns `asm_1.c` under `-flto` so the same runtime PCS contract is checked after link-time optimization. Its purpose is to catch LTO-only calling-convention regressions.

## Important APIs/data structures
the file mainly relies on dg directives plus AArch64 SVE backend lowering.

## Control flow
This file has no local control flow beyond including `asm_1.c`. All substantive behavior comes from the included run test, but the build options add LTO so the same logic is validated after whole-program optimization.

## Dependencies
headers: "asm_1.c"; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support; hardware SVE support through `aarch64_sve_hw` for run-mode execution.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; the inline `asm` definitions model separately assembled callees without needing an external object file.

## Risks
Because the callee body is external assembly, GCC cannot repair a PCS mismatch at link time. Any regression in how arguments or results are classified would surface as wrong answers at runtime even though the translation unit still builds.

## Test/build signals
`dg-do`: compile; `dg-options`: -O2 -flto -ffixed-z0 -ffixed-p0; `dg-final` blocks: 0; `check-function-bodies`: 0; `scan-assembler*`: 0; `dg-error`: 0; LTO is enabled, so the PCS is checked after link-time optimization; requires real SVE hardware support in the testsuite effective-target machinery.
