# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/test_4.c

## Purpose
This file is an AAPCS64 parameter-passing conformance test. It names a specific argument layout rule, feeds values through the shared `abitest` framework, and checks that GCC assigns those values to the mandated core/SIMD registers or stack slots.

## Important APIs/Data Structures
Preprocessor hooks/macros used here include VFP, TESTFILE. The key pseudo-APIs are the harness macros from `abitest.h`/`abitest-2.h`: `ARG`, `LAST_ARG`, `ANON`, `ANON_PROMOTED`, `PTR`, and `FUNC_VAL_CHECK`, which encode ABI expectations in source form.

## Control Flow
The source is split into a data/setup half and an `IN_FRAMEWORK` half. Outside the framework it defines constants, helper initialization, and `TESTFILE`; inside the framework it expands `ARG`/`ANON`/`FUNC_VAL_CHECK` macros that encode the exact ABI locations expected for each value.

## Dependencies
Local dependencies from the listed set are sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/abitest.h. Compiler-provided or system headers referenced directly are abitest.h. All runnable AAPCS64 cases depend on the shared harness contract: `abitest-common.h` defines the saved-register offsets, `abitest.S` materializes the snapshot, and `validate_memory.h` performs byte-level comparison for tricky layouts.

## Integration Points
The source is tightly integrated with the AAPCS64 mini-framework: the test file is included as data by shared headers, expanded into call/check code, and in many cases paired with `abitest.S` so raw register/stack state can be inspected. Observed harness directives include dg-require-effective-target arm_hard_vfp_ok , dg-require-effective-target arm32 , dg-options "-O -mfpu=vfp -mfloat-abi=hard" .

## Risks
The main risk is hidden coupling between the macro DSL, hard-coded register offsets, and the assembly harness. If one piece changes without the others, the test can fail in ways that look like ABI regressions but are really framework drift.

## Test/Build Signals
Notable build options: dg-options "-O -mfpu=vfp -mfloat-abi=hard" . Target gating: dg-require-effective-target arm_hard_vfp_ok , dg-require-effective-target arm32 .
