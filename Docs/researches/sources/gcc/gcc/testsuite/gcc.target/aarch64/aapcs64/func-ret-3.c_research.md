# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/func-ret-3.c

## Purpose
This file validates AAPCS64 function result return conventions. It routes returned values through the assembly harness so the exact architectural return location can be inspected before the caller clobbers it.

## Important APIs/Data Structures
Named functions visible in the file include init_data. Important declared types/data structures include struct hfa_fx1_t, struct hfa_fx2_t, struct hfa_dx2_t, struct hfa_dx4_t. Preprocessor hooks/macros used here include TESTFILE, HAS_DATA_INIT_FUNC. The key pseudo-APIs are the harness macros from `abitest.h`/`abitest-2.h`: `ARG`, `LAST_ARG`, `ANON`, `ANON_PROMOTED`, `PTR`, and `FUNC_VAL_CHECK`, which encode ABI expectations in source form.

## Control Flow
The source is split into a data/setup half and an `IN_FRAMEWORK` half. Outside the framework it defines constants, helper initialization, and `TESTFILE`; inside the framework it expands `ARG`/`ANON`/`FUNC_VAL_CHECK` macros that encode the exact ABI locations expected for each value.

## Dependencies
Local dependencies from the listed set are sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/type-def.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/abitest-2.h. Compiler-provided or system headers referenced directly are type-def.h, abitest-2.h. All runnable AAPCS64 cases depend on the shared harness contract: `abitest-common.h` defines the saved-register offsets, `abitest.S` materializes the snapshot, and `validate_memory.h` performs byte-level comparison for tricky layouts. DejaGnu explicitly injects extra source files at build time, so the observed behavior depends on the multi-file test composition rather than this file alone.

## Integration Points
The source is tightly integrated with the AAPCS64 mini-framework: the test file is included as data by shared headers, expanded into call/check code, and in many cases paired with `abitest.S` so raw register/stack state can be inspected. Observed harness directives include dg-require-effective-target aarch64_big_endian , dg-additional-options "-mbranch-protection=none" , dg-additional-sources "abitest.S" .

## Risks
The main risk is hidden coupling between the macro DSL, hard-coded register offsets, and the assembly harness. If one piece changes without the others, the test can fail in ways that look like ABI regressions but are really framework drift.

## Test/Build Signals
Notable build options: dg-additional-options "-mbranch-protection=none" . Target gating: dg-require-effective-target aarch64_big_endian .
