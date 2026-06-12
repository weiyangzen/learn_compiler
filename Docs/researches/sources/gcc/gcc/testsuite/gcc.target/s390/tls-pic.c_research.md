# Research: sources/gcc/gcc/testsuite/gcc.target/s390/tls-pic.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `tls-pic.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down global-dynamic and local-dynamic TLS code generation for PIC s390 builds. The scenario is shaped by compiler options such as -O3 -fPIC.

## Important APIs/data structures
- Direct include dependencies: "tls.h".

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Final validation is delegated partly to scan directives such as \tbrasl\t%r14,__tls_get_offset@PLT:tls_gdcall:foo\n, \tbrasl\t%r14,__tls_get_offset@PLT:tls_ldcall, so DejaGNU checks compiler artifacts after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -fPIC.
- Source-level include dependencies: "tls.h".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially \tbrasl\t%r14,__tls_get_offset@PLT:tls_gdcall:foo\n, \tbrasl\t%r14,__tls_get_offset@PLT:tls_ldcall, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Neighboring fixture headers or sibling source inclusions provide shared scaffolding via "tls.h".

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit \tbrasl\t%r14,__tls_get_offset@PLT:tls_gdcall:foo\n, \tbrasl\t%r14,__tls_get_offset@PLT:tls_ldcall while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -fPIC.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times {\tbrasl\t%r14,__tls_get_offset@PLT:tls_gdcall:foo\n} 1 } } */, /* { dg-final { scan-assembler-times {\tbrasl\t%r14,__tls_get_offset@PLT:tls_ldcall} 1 } } */.
