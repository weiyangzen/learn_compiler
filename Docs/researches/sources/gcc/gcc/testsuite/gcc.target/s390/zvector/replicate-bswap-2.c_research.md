# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/replicate-bswap-2.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `replicate-bswap-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down S/390 zVector coverage for the `replicate-bswap-2` scenario. The concrete callable surface in the file is vlbrreph, vlbrrepf, vlbrrepg. Scenario-shaping compiler options include -O3 -mzarch -march=arch13 -mzvector -fno-asynchronous-unwind-tables -dp.

## Important APIs/data structures
- Function definitions in the file: vlbrreph, vlbrrepf, vlbrrepg.
- Direct include dependencies that provide the effective API: <vecintrin.h>.
- Builtins exercised directly by the testcase: __builtin_bswap16, __builtin_bswap32, __builtin_bswap64.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 3 `return` site(s).
- Final validation is partly delegated to scan directives such as vlbrreph.*\n\tvlbrreph.*vec_splats_bswap_elemv8hi, vlbrrepf.*\n\tvlbrrepf.*vec_splats_bswap_elemv4si, vlbrrepg.*\n\tvlbrrepg.*vec_splats_bswap_elemv2di, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are vlbrreph, vlbrrepf, vlbrrepg.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=arch13 -mzvector -fno-asynchronous-unwind-tables -dp.
- Source-level include dependencies: <vecintrin.h>.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vlbrreph.*\n\tvlbrreph.*vec_splats_bswap_elemv8hi, vlbrrepf.*\n\tvlbrrepf.*vec_splats_bswap_elemv4si, vlbrrepg.*\n\tvlbrrepg.*vec_splats_bswap_elemv2di, which couples the testcase to target-specific instruction selection or optimization decisions.
- Builtins like __builtin_bswap16, __builtin_bswap32, __builtin_bswap64 form the direct bridge between C source and target-specific expand/lower logic.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vlbrreph.*\n\tvlbrreph.*vec_splats_bswap_elemv8hi, vlbrrepf.*\n\tvlbrrepf.*vec_splats_bswap_elemv4si, vlbrrepg.*\n\tvlbrrepg.*vec_splats_bswap_elemv2di while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=arch13 -mzvector -fno-asynchronous-unwind-tables -dp.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vlbrreph.*\n\tvlbrreph.*vec_splats_bswap_elemv8hi" 1 } } */, /* { dg-final { scan-assembler-times "vlbrrepf.*\n\tvlbrrepf.*vec_splats_bswap_elemv4si" 1 } } */, /* { dg-final { scan-assembler-times "vlbrrepg.*\n\tvlbrrepg.*vec_splats_bswap_elemv2di" 1 } } */.
