# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/cr_shrink-wrap.c

## Purpose

`cr_shrink-wrap.c` is a PowerPC testsuite case that captures one target feature, regression, or code-generation expectation for GCC.

## Important APIs/Data Structures

Important local helpers/functions are foo.

## Control Flow

Control flow is intentionally minimal. The test exposes a small function or declaration pattern that drives one optimizer/backend decision, and the final DejaGnu checks validate the resulting dump or assembly.

## Dependencies

Option dependencies: dg-options "-O2 -fdump-rtl-pro_and_epilogue" .

## Integration Points

The primary integration point is an optimizer dump pass rather than a runtime API: the source is shaped to trigger a specific RTL pass, and DejaGnu scans the dump text for evidence that the pass executed the intended transformation.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence.

## Test/Build Signals

Primary harness mode: dg-do compile . Compilation options: dg-options "-O2 -fdump-rtl-pro_and_epilogue" . Final pass/fail signals come from: /* { dg-final { scan-rtl-dump-times "Performing shrink-wrapping" 1 "pro_and_epilogue" } } */.
