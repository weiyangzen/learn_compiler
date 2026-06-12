# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/aapcs64/ice_1.c

## Purpose
This file is a reduced AAPCS64 regression case that used to trigger an internal compiler error or bad ABI classification. It is intentionally small so a compile-only run can isolate the frontend/backend boundary that previously failed.

## Important APIs/Data Structures
Named functions visible in the file include foo. Important declared types/data structures include struct passing, struct AAAA, struct AAAA. The key pseudo-APIs are the harness macros from `abitest.h`/`abitest-2.h`: `ARG`, `LAST_ARG`, `ANON`, `ANON_PROMOTED`, `PTR`, and `FUNC_VAL_CHECK`, which encode ABI expectations in source form.

## Control Flow
The file is mostly declarative: GCC compiles the type pattern, then the surrounding ABI framework determines whether register allocation, stack layout, or return classification matches the encoded expectations.

## Dependencies
All runnable AAPCS64 cases depend on the shared harness contract: `abitest-common.h` defines the saved-register offsets, `abitest.S` materializes the snapshot, and `validate_memory.h` performs byte-level comparison for tricky layouts.

## Integration Points
The source is tightly integrated with the AAPCS64 mini-framework: the test file is included as data by shared headers, expanded into call/check code, and in many cases paired with `abitest.S` so raw register/stack state can be inspected. This source carries little or no inline DejaGnu metadata, which suggests surrounding `.exp` logic or historical testsuite conventions provide the build context.

## Risks
The main risk is hidden coupling between the macro DSL, hard-coded register offsets, and the assembly harness. If one piece changes without the others, the test can fail in ways that look like ABI regressions but are really framework drift.

## Test/Build Signals
Inline test metadata is sparse here. The strongest build signal is simply whether the translation unit compiles, links, or behaves correctly inside the surrounding testsuite driver.
