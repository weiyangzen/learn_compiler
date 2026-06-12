# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vxe2/vstbr-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vstbr-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vxe2`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 Vector Enhancements Facility 2 scenario. It exists to lock down The addend X ensures that a STORE REVERSE and not a LOAD REVERSE is emitted.. The concrete callable surface in the file is vlbrh, vlbrf, vlbrg.

## Important APIs/data structures
- Function definitions in the file: vlbrh, vlbrf, vlbrg.
- Builtins exercised directly by the testcase: __builtin_bswap16, __builtin_bswap32, __builtin_bswap64.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 3 `for` loop(s).
- Final validation is partly delegated to scan directives such as \tvstbrh\t, \tvstbrf\t, \tvstbrg\t, \tvperm\t, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are vlbrh, vlbrf, vlbrg.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- The backend contract being exercised is primarily in the S/390 Vector Enhancements Facility 2 pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \tvstbrh\t, \tvstbrf\t, \tvstbrg\t, \tvperm\t, which couples the testcase to target-specific instruction selection or optimization decisions.
- Builtins like __builtin_bswap16, __builtin_bswap32, __builtin_bswap64 form the direct bridge between C source and target-specific expand/lower logic.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit \tvstbrh\t, \tvstbrf\t, \tvstbrg\t, \tvperm\t while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler {\tvstbrh\t} } } */, /* { dg-final { scan-assembler {\tvstbrf\t} } } */, /* { dg-final { scan-assembler {\tvstbrg\t} } } */, /* { dg-final { scan-assembler-not {\tvperm\t} } } */.
