# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/pcs_attribute.c

## Purpose
This file exercises AArch64 PCS/variant PCS attribute emission. It is a compile-mode GCC testsuite case for AArch64 whose observable result is checked through 1 diagnostic annotation(s) rather than reusable program output. The leading non-directive comment highlights: Test that the assignment of f (with the attribute) to function pointer g (with no attribute) results in an error..

## Important APIs/data structures
Primary code-visible elements are small scalar-only helpers. The file does not rely on explicit include directives. Attributes/pragmas of interest: aarch64_vector_pcs. There are no explicit GCC builtins or Arm intrinsic calls in the source body.

## Control flow
Control flow is intentionally secondary here: compilation reaches annotated declarations or definitions where the testsuite expects specific diagnostics, and the testcase succeeds when the compiler reports exactly those messages.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. The test also relies on AArch64-specific frontend, ABI, or driver behavior rather than target-independent C semantics alone.

## Integration points
The testcase integrates with the AArch64 backend, AArch64 ABI and `.variant_pcs` annotation.

## Risks
Diagnostic cases must track exact wording closely enough to catch regressions without becoming too fragile across message cleanups.

## Test/build signals
DejaGnu mode: `compile`. Expected diagnostics are embedded inline: void (*g)(void) = f; /* { dg-error "incompatible pointer type" } */. There are no `dg-final` scan directives; success is determined by compilation or execution outcome.
