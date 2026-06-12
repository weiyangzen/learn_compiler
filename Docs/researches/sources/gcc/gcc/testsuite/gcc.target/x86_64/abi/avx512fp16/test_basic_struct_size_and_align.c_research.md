# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/avx512fp16/test_basic_struct_size_and_align.c

## Purpose
- Verifies single-member struct size and alignment classification for the avx512fp16 type set, including special vector members when enabled.

## Important APIs/Data Structures
- Macro-generated check helpers from `macros.h` such as `check_size`, `check_align`, `check_array_size_and_align`, `check_struct_and_union3`, and `run_signed_tests*` drive the assertions.
- Expected constants come from `defines.h` via names like `TYPE_SIZE_*`, `TYPE_ALIGN_*`, and feature gates such as `CHECK_M64_M128`, `CHECK_LONG_DOUBLE`, or `CHECK_INT128`.
- Notable entry points in this file: `do_test`.

## Control Flow
- The harness-provided `main` calls `do_test`, and `do_test` expands macro families that instantiate one-member aggregates for each enabled type and check their size/alignment contracts.

## Dependencies
- Direct includes: `avx512fp16-xmm-check.h`, `defines.h`, `macros.h`.

## Integration Points
- This file integrates into the GCC x86_64 ABI regression suite as a self-checking layout test; it contributes coverage for the `avx512fp16` variant by encoding expected constants directly in source.

## Risks
- The expected constants are target- and mode-sensitive. Any silent drift in data-model assumptions, feature gates, or long-double configuration can cause broad false positives or false negatives.
- Because the checks are mostly macro-expanded assertions, a broken helper macro could invalidate many cases at once while leaving little file-local context in the failure trace.

## Test/Build Signals
- Primary signal is successful execution through the family harness: `do_test` completes, assertions stay quiet, and the header-provided `main` returns normally.
