# Research: sources/gcc/gcc/testsuite/gcc.target/s390/htm-builtins-2.c

## Purpose
This file is a GCC testsuite runtime testcase named `htm-builtins-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Functional tests of the htm __TM_... macros. Its main purpose is to lock down the S/390 hardware transactional memory builtins, constants, and restart/abort corner cases. The concrete callable surface in this file is `dump_tdb`, `make_fake_tdb`, `check_abort_code_in_tdb`, `init_cache`, `test_abort_classification`, `test_cc_classification`, `test_tbegin_ntstg_tend`, `test_tbegin_ntstg_tabort`, `__TM_simple_begin`, `test_tbegin_aborts`, `test_tbegin_tdb`, `test_etnd`, and 3 more. Scenario-shaping options include `-O3 -march=zEC12 -mzarch`.

## Important APIs/data structures
Defined entry points include `dump_tdb`, `make_fake_tdb`, `check_abort_code_in_tdb`, `init_cache`, `test_abort_classification`, `test_cc_classification`, `test_tbegin_ntstg_tend`, `test_tbegin_ntstg_tabort`, `__TM_simple_begin`, `test_tbegin_aborts`, `test_tbegin_tdb`, `test_etnd`, `run_one_test`, `run_all_tests`, and 1 more. Important local data structures include typedefs `test_table_entry_t`, `abort_user_t`, `abort_t`, `void`, structs `test_table_entry_t`. File-scope objects or declarations include `local_tdb`, `global_int`, `global_u64`, `global_float_1`, `global_float_2`, `global_float_3`. Macro-generated API or testcase scaffolding comes from `DEFAULT_ABORT_ADDRESS(0x12345678u)`, `TEST_DF_REP(name)`, `TEST_DF_REP(test_tbegin_ntstg_tend)`, `TEST_DF_REP(test_tbegin_ntstg_tabort)`, `TEST_DF_REP(test_tbegin_aborts)`, `TEST_DF_REP(test_tbegin_tdb)`, `TEST_DF_REP(test_etnd)`, `TEST_NO_REP(name)`, `TEST_NO_REP(init_cache)`, `TEST_NO_REP(test_abort_classification)`, `TEST_NO_REP(test_cc_classification)`. Supporting local macros include `DEFAULT_MAX_REPETITIONS`, `DEFAULT_REQUIRED_QUORUM`, `DEFAULT_ABORT_ADDRESS`, `TEST_DF_REP`, `TEST_NO_REP`. GCC attributes participating in semantics include `aligned`. Included headers contributing declarations or target intrinsics are `<stdio.h>`, `<string.h>`, `<inttypes.h>`, `<htmxlintrin.h>`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Macro expansion through `DEFAULT_ABORT_ADDRESS`, `TEST_DF_REP`, `TEST_NO_REP` creates repeated test instances without duplicating handwritten control flow. Raw source flow markers include 5 `for` loop(s), 64 `if` condition(s), 65 `return` site(s). Named functions participating directly are `dump_tdb`, `make_fake_tdb`, `check_abort_code_in_tdb`, `init_cache`, `test_abort_classification`, `test_cc_classification`, `test_tbegin_ntstg_tend`, `test_tbegin_ntstg_tabort`, `__TM_simple_begin`, `test_tbegin_aborts`, `test_tbegin_tdb`, `test_etnd`, `run_one_test`, `run_all_tests`, and 1 more.

## Dependencies
DejaGNU drives it with mode `run`. Target gating depends on effective-target checks such as `htm`. Compiler-option dependencies include `-O3 -march=zEC12 -mzarch`. Source-level include dependencies are `<stdio.h>`, `<string.h>`, `<inttypes.h>`, `<htmxlintrin.h>`. It also depends on GCC correctly parsing attributes such as `aligned`. The HTM cases also depend on `htmintrin.h` and on a target configuration whose `-march` level exposes the transactional-execution builtins being tested.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Attribute handling through `aligned` is part of the integration surface.

## Risks
Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `run`. Target gates: `htm`. Compiler options: `-O3 -march=zEC12 -mzarch`.
