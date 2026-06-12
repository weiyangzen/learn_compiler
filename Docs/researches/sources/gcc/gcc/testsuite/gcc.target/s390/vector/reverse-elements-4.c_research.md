# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/reverse-elements-4.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `reverse-elements-4.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down recognition of element-reversal patterns and their mapping to dedicated s390 vector permutes. The scenario is shaped by compiler options such as -O3 -mzarch -march=z15. The visible callable surface is v16qi, v8hi, v4si, v2di, v4sf, v2df.

## Important APIs/data structures
- Function definitions in the file: v16qi, v8hi, v4si, v2di, v4sf, v2df.
- Data-structure surface: typedefs V16QI, V8HI, V4SI, V2DI, V4SF, V2DF.
- GCC attributes used as part of the contract: vector_size.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 6 `for` loop(s), 6 `return` site(s).
- Final validation is delegated partly to scan directives such as \tvlbrq\t, \tvler[hfg]\t, \tvperm\t, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are v16qi, v8hi, v4si, v2di, v4sf, v2df.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements s390_vxe2.
- In-source compiler-option dependencies: -O3 -mzarch -march=z15.
- Attribute and ABI-sensitive behavior depends on GCC honoring: vector_size.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially \tvlbrq\t, \tvler[hfg]\t, \tvperm\t, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Attribute handling is part of the integration surface through vector_size.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit \tvlbrq\t, \tvler[hfg]\t, \tvperm\t while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z15.
- Effective-target gating: s390_vxe2.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times {\tvlbrq\t} 1 } } */, /* { dg-final { scan-assembler-times {\tvler[hfg]\t} 5 } } */, /* { dg-final { scan-assembler-not {\tvperm\t} } } */.
