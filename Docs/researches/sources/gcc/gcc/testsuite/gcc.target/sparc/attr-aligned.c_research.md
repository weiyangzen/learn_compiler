# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/attr-aligned.c

## Purpose
Verify that valid alignment on functions is accepted and results in the alignment expected for the target and that alignment of zero is ignored with a warning. No alignment specified. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants.

## Important APIs/Data Structures
- Defined functions: `f`.
- Builtins/APIs under test: `__builtin_has_attribute`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.
- Attributes/signatures that matter for lowering: `aligned (n`.

## Control Flow
- Control enters through `f` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- This file depends mainly on the GCC testsuite harness and its local source body.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_has_attribute`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.

## Risks
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- There are no `dg-final` scan directives in this file, so the primary signal is whether compile/link/run succeeds under the requested target settings.
