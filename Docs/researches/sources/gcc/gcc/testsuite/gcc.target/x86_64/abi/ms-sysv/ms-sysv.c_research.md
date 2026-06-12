# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/ms-sysv/ms-sysv.c

## Purpose
- Runs the generated mixed-ABI call matrix and validates register preservation, stack alignment, and return values.

## Important APIs/Data Structures
- Primary functions or helpers in this file: `PASTE_STR2`, `__attribute__`, `test_descr`, `print_header`, `compare_reg128`, `compare_reg64`, `usage`, `long_optarg`.
- Important data structures or type shells: `test_data`, `regdata`, `reg_data_sets`, `flags`, `alignment_option`, `shrink_wrap_option`.
- Locally defined macros/constants include `PASTE_STR2`, `PASTE_STR1`, `PASTE_STR`, `TEST_DATA_OFFSET`.

## Control Flow
- init_test seeds test_data with randomized register images and the chosen alignment/shrink-wrap mode before dispatch.
- do_test_body saves live registers, loads randomized values, calls the generated target function, snapshots post-call state, restores registers, and returns to the original caller.
- Generated do_tests entries walk the variant matrix and check_results plus signal/error handling turn ABI mismatches into test failures.

## Dependencies
- Includes: `<stdio.h>`, `<string.h>`, `<stdlib.h>`, `<signal.h>`, `<unistd.h>`, `<stdint.h>`.
- DejaGNU directives decide whether the file is compiled or run and may add helper sources or extra options.
- The code assumes an x86-64 environment and uses target-specific scalar/vector types and register-capture helpers when present.

## Integration Points
- Belongs to gcc.target/x86_64/abi, where the same baseline headers and asm wrappers are reused across many ABI classification tests.
- Its assertions or declarations feed directly into GCC testsuite pass/fail status, so failures usually indicate a calling-convention or layout regression rather than application logic breakage.

## Risks
- The test encodes the SysV x86-64 ABI quite literally, so changes in register capture helpers or target feature gating can produce widespread failures.
- This harness is sensitive to stack alignment, naked-asm conventions, and OS-specific symbol naming, so backend or assembler changes can break it in non-obvious ways.

## Test/Build Signals
- /* { dg-do run } */
- /* { dg-additional-sources "do-test.S" } */
- /* { dg-additional-options "-Wall" } */
