# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/abitest-2.h

## Purpose
This file is framework code for the AArch64 AAPCS64 tests. It does not stand alone as a user program; instead it supplies shared types, macros, validation logic, or assembly scaffolding that many ABI conformance tests expand through inclusion.

## Important APIs/Data Structures
Named functions visible in the file include main. Preprocessor hooks/macros used here include FUNC_BASE_NAME, FUNC_NAME_COMBINE, FUNC_NAME_1, FUNC_NAME, TEST_FUNC_BASE_NAME, TEST_FUNC_NAME, and 6 more. The key interfaces are the generated `func_return_val_*` and `testfunc_*` families plus the global `testfunc_ptr`/`saved_return_address` handshake with `abitest.S`.

## Control Flow
The header runs in three stages through repeated inclusion of `TESTFILE`: first it emits checker callbacks, then it emits return-value-producing functions, and finally `main` iterates those generated cases to trigger `myfunc` on return.

## Dependencies
Local dependencies from the listed set are sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/abitest-common.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/validate_memory.h. Compiler-provided or system headers referenced directly are abitest-common.h, validate_memory.h. All runnable AAPCS64 cases depend on the shared harness contract: `abitest-common.h` defines the saved-register offsets, `abitest.S` materializes the snapshot, and `validate_memory.h` performs byte-level comparison for tricky layouts.

## Integration Points
The source is tightly integrated with the AAPCS64 mini-framework: the test file is included as data by shared headers, expanded into call/check code, and in many cases paired with `abitest.S` so raw register/stack state can be inspected. This source carries little or no inline DejaGnu metadata, which suggests surrounding `.exp` logic or historical testsuite conventions provide the build context.

## Risks
The main risk is hidden coupling between the macro DSL, hard-coded register offsets, and the assembly harness. If one piece changes without the others, the test can fail in ways that look like ABI regressions but are really framework drift.

## Test/Build Signals
Inline test metadata is sparse here. The strongest build signal is simply whether the translation unit compiles, links, or behaves correctly inside the surrounding testsuite driver.
