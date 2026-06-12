# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/va_arg-4.c

## Purpose
This file validates AAPCS64 variadic argument retrieval. It drives the `stdarg` path in the shared harness so GCC must both classify incoming unnamed arguments correctly and generate matching `va_arg` access code.

## Important APIs/Data Structures
Named functions visible in the file include init_data. Important declared types/data structures include struct hfa_fx1_t, struct hfa_fx2_t, struct hfa_dx2_t, struct hfa_dx4_t. Preprocessor hooks/macros used here include AAPCS64_TEST_STDARG, TESTFILE, HAS_DATA_INIT_FUNC. The key pseudo-APIs are the harness macros from `abitest.h`/`abitest-2.h`: `ARG`, `LAST_ARG`, `ANON`, `ANON_PROMOTED`, `PTR`, and `FUNC_VAL_CHECK`, which encode ABI expectations in source form.

## Control Flow
The source is split into a data/setup half and an `IN_FRAMEWORK` half. Outside the framework it defines constants, helper initialization, and `TESTFILE`; inside the framework it expands `ARG`/`ANON`/`FUNC_VAL_CHECK` macros that encode the exact ABI locations expected for each value.

## Dependencies
Local dependencies from the listed set are sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/type-def.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/abitest.h. Compiler-provided or system headers referenced directly are type-def.h, abitest.h. All runnable AAPCS64 cases depend on the shared harness contract: `abitest-common.h` defines the saved-register offsets, `abitest.S` materializes the snapshot, and `validate_memory.h` performs byte-level comparison for tricky layouts.

## Integration Points
The source is tightly integrated with the AAPCS64 mini-framework: the test file is included as data by shared headers, expanded into call/check code, and in many cases paired with `abitest.S` so raw register/stack state can be inspected. This source carries little or no inline DejaGnu metadata, which suggests surrounding `.exp` logic or historical testsuite conventions provide the build context.

## Risks
The main risk is hidden coupling between the macro DSL, hard-coded register offsets, and the assembly harness. If one piece changes without the others, the test can fail in ways that look like ABI regressions but are really framework drift. Endian-sensitive offsets are another risk area because some expectations move within a saved register slot between little- and big-endian builds.

## Test/Build Signals
Inline test metadata is sparse here. The strongest build signal is simply whether the translation unit compiles, links, or behaves correctly inside the surrounding testsuite driver.
