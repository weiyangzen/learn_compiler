# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/pcs_attribute-3.c

## Purpose
This file exercises AArch64 PCS/variant PCS attribute emission. It is a compile-mode GCC testsuite case for AArch64 whose observable result is checked through 12 assembler expectation(s) rather than reusable program output. The source defines `f_local_basepcs, void, f_local_vpcs`. The leading non-directive comment highlights: Test that .variant_pcs is emitted for vector PCS symbol references..

## Important APIs/data structures
Primary code-visible elements are defined functions `f_local_basepcs, void, f_local_vpcs`, array-based test data. The file does not rely on explicit include directives. Attributes/pragmas of interest: aarch64_vector_pcs, ifunc ("f_ifunc_basepcs_resolver", ifunc ("f_ifunc_vpcs_resolver", visibility ("hidden". There are no explicit GCC builtins or Arm intrinsic calls in the source body. Named macros introduced locally: ATTR.

## Control flow
The file primarily defines `f_local_basepcs, void, f_local_vpcs` and lets the testsuite inspect the generated compiler output for those symbols. Calls among local helpers include `f_local_basepcs, void, f_local_vpcs`. There is little or no standalone program orchestration beyond feeding the optimizer or instruction selector the intended pattern.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. Effective-target gates: aarch64_variant_pcs. The test also relies on AArch64-specific frontend, ABI, or driver behavior rather than target-independent C semantics alone.

## Integration points
The testcase integrates with the AArch64 backend, final assembler emission, AArch64 ABI and `.variant_pcs` annotation. Assembler regexes provide the final integration point with instruction selection, scheduling, symbol naming, or relocation emission.

## Risks
Assembler regexes may overfit instruction spelling, scheduling, or register allocation choices that are semantically interchangeable.

## Test/build signals
DejaGnu mode: `compile`. Effective-target prerequisites: aarch64_variant_pcs. Post-build verification uses 12 assembler scan(s).
