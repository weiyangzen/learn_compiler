# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/abitest.h

## Purpose
This file is framework code for the AArch64 AAPCS64 tests. It does not stand alone as a user program; instead it supplies shared types, macros, validation logic, or assembly scaffolding that many ABI conformance tests expand through inclusion.

## Important APIs/Data Structures
Named functions visible in the file include testfunc, dummy_func, main. Preprocessor hooks/macros used here include LAST_NAMED_ARG_ID, VA_START_1, VA_START, DUMP_ARG, DUMP_ARG, AARCH64_MACRO_DEF_CHECK_INCOMING_ARGS, and 6 more. The central API surface is `myfunc`, `testfunc`, optional `stdarg_func`, and the macro-driven inclusion of `TESTFILE` that synthesizes concrete prototypes and validation code.

## Control Flow
The file has two preprocessor-selected flows. In parameter tests it builds a concrete `myfunc` prototype and a `testfunc` checker; in variadic tests it also synthesizes `stdarg_func`, re-materializes named and unnamed arguments into locals, and forwards them into the same checking path.

## Dependencies
Local dependencies from the listed set are sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/abitest-common.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/validate_memory.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/macro-def.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/macro-def.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/macro-def.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/macro-def.h, and 3 more. Compiler-provided or system headers referenced directly are abitest-common.h, validate_memory.h, macro-def.h, macro-def.h, stdarg.h, macro-def.h, and 4 more. All runnable AAPCS64 cases depend on the shared harness contract: `abitest-common.h` defines the saved-register offsets, `abitest.S` materializes the snapshot, and `validate_memory.h` performs byte-level comparison for tricky layouts.

## Integration Points
The source is tightly integrated with the AAPCS64 mini-framework: the test file is included as data by shared headers, expanded into call/check code, and in many cases paired with `abitest.S` so raw register/stack state can be inspected. This source carries little or no inline DejaGnu metadata, which suggests surrounding `.exp` logic or historical testsuite conventions provide the build context.

## Risks
The main risk is hidden coupling between the macro DSL, hard-coded register offsets, and the assembly harness. If one piece changes without the others, the test can fail in ways that look like ABI regressions but are really framework drift. Endian-sensitive offsets are another risk area because some expectations move within a saved register slot between little- and big-endian builds.

## Test/Build Signals
Inline test metadata is sparse here. The strongest build signal is simply whether the translation unit compiles, links, or behaves correctly inside the surrounding testsuite driver.
