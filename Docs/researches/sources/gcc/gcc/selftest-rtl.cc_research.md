# Research: sources/gcc/gcc/selftest-rtl.cc

## Purpose
`selftest-rtl.cc` provides test-only helpers for GCC RTL selftests: value and pointer equality assertions for `rtx`, a small fixture for loading dumped RTL functions, and a utility to locate instructions by UID in the current RTL stream.

## Important APIs/Data Structures
- `assert_rtx_eq_at(...)` compares two `rtx` values structurally using `rtx_equal_p`, reports pass/fail through the selftest framework, and prints RTL on mismatch.
- `assert_rtx_ptr_eq_at(...)` compares `rtx` objects by pointer identity, also printing both address and RTL contents on failure.
- `rtl_dump_test::rtl_dump_test(...)` loads an RTL function body from a dumped file path and asserts success.
- `rtl_dump_test::~rtl_dump_test()` tears down global function state by clearing `current_function_decl`, freeing `cfun`, resetting the current function, and releasing the owned path string.
- `get_insn_by_uid(int uid)` scans `get_insns()` linearly and returns the first instruction whose `INSN_UID` matches.

## Control Flow
- The assertion helpers fast-path success by calling `::selftest::pass(...)`; on failure they emit detailed diagnostics to `stderr`, dump RTL with `print_rtl`, and `abort()`.
- `rtl_dump_test` acts like a scoped fixture: construction establishes the parsed RTL function in global compiler state, and destruction performs the required cleanup so later tests start clean.
- `get_insn_by_uid()` is a simple sequential traversal over the current instruction chain, returning early on match or `NULL` if absent.

## Dependencies
- Includes backend and RTL infrastructure such as `backend.h`, `target.h`, `rtl.h`, `emit-rtl.h`, `read-rtl-function.h`, and `read-md.h`.
- Uses GCC selftest support via `selftest.h` and declarations from `selftest-rtl.h`.
- References global compiler state (`cfun`, `current_function_decl`) and memory management helpers (`free_after_compilation`, `set_cfun`).
- Entire file is compiled only when `CHECKING_P` is true.

## Integration Points
- Supports unit-style tests that need to read saved RTL dumps and make precise assertions about resulting instruction trees.
- The fixture and helpers likely back tests declared in `selftest-rtl.h` and other GCC selftest translation units.
- Interacts with global RTL/function state, so it is a bridge between isolated selftests and GCC's normal function-level backend machinery.

## Risks
- The fixture mutates global compiler state, so missing destructor execution or misuse across overlapping tests could contaminate later tests.
- `get_insn_by_uid()` is linear and assumes the current RTL stream is valid; in corrupted or partially initialized state it offers no defensive checks beyond natural traversal.
- Failure handling uses `abort()` after printing diagnostics, which is appropriate for selftests but means partial cleanup will not run after assertion failures.

## Test/Build Signals
- `CHECKING_P` gating confirms this is selftest-only support code.
- Strong failure diagnostics are built in: file/line/function context, structural or pointer mismatch details, and printed RTL dumps.
- Successful execution of tests using `rtl_dump_test` is also an indirect signal that dumped RTL readers and cleanup paths are functioning correctly.
