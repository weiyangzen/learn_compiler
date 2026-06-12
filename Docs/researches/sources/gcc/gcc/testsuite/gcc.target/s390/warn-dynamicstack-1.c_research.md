# Research: sources/gcc/gcc/testsuite/gcc.target/s390/warn-dynamicstack-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `warn-dynamicstack-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. DejaGNU drives it as a `compile target s390*-*-*` case, and the embedded directives define the observable success criteria for this target-specific backend scenario. It exists to lock down Check that the stack pointer is decreased only once in a funtion with runtime aligned stack variables and -mwarn-dynamicstack does not generate a warning.. The concrete callable surface in the file is foo. Scenario-shaping compiler options include -O2 -mwarn-dynamicstack.

## Important APIs/data structures
- Function definitions in the file: foo.
- GCC attributes participating in semantics or code generation: aligned.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Final validation is partly delegated to scan directives such as %r15,-, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are foo.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target s390*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -mwarn-dynamicstack.
- Attribute parsing or optimization decisions depend on GCC honoring: aligned.
- The backend contract being exercised is primarily in the target-specific backend pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially %r15,-, which couples the testcase to target-specific instruction selection or optimization decisions.
- Attribute handling is part of the contract through aligned.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit %r15,- while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target s390*-*-*`.
- In-source build options: -O2 -mwarn-dynamicstack.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "%r15,-" 1 } } */.
