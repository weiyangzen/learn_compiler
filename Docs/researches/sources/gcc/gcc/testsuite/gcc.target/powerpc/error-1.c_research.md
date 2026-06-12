# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/error-1.c

## Purpose
This file is a GCC testsuite diagnostic testcase named `error-1.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target powerpc*-*-*` case, and the embedded directives define what counts as success. It is a negative-option compatibility test that exists to keep target-flag validation strict before code generation proceeds. The visible callable surface is foo. Scenario-shaping compiler options include -O -mvsx -mno-altivec.

## Important APIs/data structures
- Function definitions in the file: foo.

## Control flow
- Control flow is intentionally trivial because the real behavior under test is option parsing or semantic rejection before interesting code generation happens.
- Observable flow-shaping constructs in the raw source include 1 `for` loop(s), 1 `return` site(s).
- Named function entry points participating directly in this flow are foo.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target powerpc*-*-*` with effective-target requirements powerpc_vsx.
- In-source compiler-option dependencies: -O -mvsx -mno-altivec.
- Conditional skip or expected-failure filters: { powerpc*-*-darwin*.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.

## Risks
- Diagnostic matching is string-sensitive, so wording or option-parser refactors can break the test even when rejection behavior is still materially correct.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.

## Test/build signals
- Primary harness mode: `dg-do compile target powerpc*-*-*`.
- In-source build options: -O -mvsx -mno-altivec.
- Effective-target gating: powerpc_vsx.
- Expected diagnostic markers embedded in the source: /* { dg-error "'-mvsx' and '-mno-altivec' are incompatible" "" { target *-*-* } 0 } */.
