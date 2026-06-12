# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/tlsle32_1.c

## Purpose
This file is an AArch64 backend test for `tlsle32_1` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Headers/helper units: `"tls_1.x"`

## Control Flow
This is a runtime test: `main` or a small helper sequence constructs inputs, invokes the code under test, and aborts if lane values or scalar results do not match the expected behavior. Any surrounding target predicates in `dg-do run` gate execution to hardware or simulator configurations that can actually execute the generated code.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `"tls_1.x"`. Execution or validation is also conditioned on effective-target predicates so the case only runs where the required ISA, TLS model, code model, or hardware feature is available.

## Integration Points
It relies on shared `.x`/`.h` support files for reusable helper code, macros, or common expectations, tying this case into a broader target-specific test family. Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract. Saved temporary cleanup shows that the test also touches the harness path that preserves assembler output for inspection and then removes it after validation.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression. Runtime cases are sensitive to target availability and can fail for environment reasons such as missing hardware support, simulator differences, or ABI mismatches rather than a true compiler bug. This case is tied to backend option parsing, relocation models, or target attributes, so platform-specific defaults can invalidate assumptions if toolchain configuration changes.

## Test/Build Signals
Harness directives: `dg-do run`; `dg-require-effective-target tls_native`; `dg-require-effective-target aarch64_tlsle32`; `dg-options "-O2 -fpic -ftls-model=local-exec -mtls-size=32 --save-temps"`; `dg-require-effective-target fpic`; `dg-final { scan-assembler-times "#:tprel_g1" 2 }`; `dg-final { scan-assembler-times "#:tprel_g0_nc" 2 }`; `dg-final { cleanup-saved-temps }`.
