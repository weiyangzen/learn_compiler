# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-scalar-cmp-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vec-scalar-cmp-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile target s390*-*-*` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down Check that we use the scalar variants of vector compares.. The concrete callable surface in the file is eq, ne, gt, ge, lt, le. Scenario-shaping compiler options include -O3 -mzarch -march=z13 -fno-asynchronous-unwind-tables.

## Important APIs/data structures
- Function definitions in the file: eq, ne, gt, ge, lt, le.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 6 `return` site(s).
- Final validation is partly delegated to scan directives such as eq:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlochie\t%r2,1, eq:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlocghie\t%r2,1, ne:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlochine\t%r2,1, ne:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlocghine\t%r2,1, gt:\n\[^:\]*\twfkdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlochih\t%r2,1, gt:\n\[^:\]*\twfkdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlocghih\t%r2,1, and 6 more, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are eq, ne, gt, ge, lt, le.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target s390*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13 -fno-asynchronous-unwind-tables.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially eq:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlochie\t%r2,1, eq:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlocghie\t%r2,1, ne:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlochine\t%r2,1, ne:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlocghine\t%r2,1, gt:\n\[^:\]*\twfkdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlochih\t%r2,1, gt:\n\[^:\]*\twfkdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlocghih\t%r2,1, ge:\n\[^:\]*\twfkdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlochihe\t%r2,1, ge:\n\[^:\]*\twfkdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlocghihe\t%r2,1, and 4 more, which couples the testcase to target-specific instruction selection or optimization decisions.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit eq:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlochie\t%r2,1, eq:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlocghie\t%r2,1, ne:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlochine\t%r2,1, ne:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlocghine\t%r2,1, and 8 more while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target s390*-*-*`.
- In-source build options: -O3 -mzarch -march=z13 -fno-asynchronous-unwind-tables.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "eq:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlochie\t%r2,1" { target { ! lp64 } } } } */, /* { dg-final { scan-assembler "eq:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlocghie\t%r2,1" { target lp64 } } } */, /* { dg-final { scan-assembler "ne:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlochine\t%r2,1" { target { ! lp64 } } } } */, /* { dg-final { scan-assembler "ne:\n\[^:\]*\twfcdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlocghine\t%r2,1" { target lp64 } } } */, /* { dg-final { scan-assembler "gt:\n\[^:\]*\twfkdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlochih\t%r2,1" { target { ! lp64 } } } } */, /* { dg-final { scan-assembler "gt:\n\[^:\]*\twfkdb\t%v\[0-9\]*,%v\[0-9\]*\n\t\[^:\]+\tlocghih\t%r2,1" { target lp64 } } } */, and 6 more.
