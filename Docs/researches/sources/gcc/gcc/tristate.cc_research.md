# Research: sources/gcc/gcc/tristate.cc

## Purpose
This file provides the implementation and selftests for GCC's small three-valued boolean utility: true, false, and unknown. It gives the middle end a compact way to represent partially-known predicates without collapsing uncertainty into a normal `bool`.

## Important APIs/Data Structures
The core type is `tristate` from `tristate.h`, backed by the enum values `TS_UNKNOWN`, `TS_TRUE`, and `TS_FALSE`. This file implements `as_string`, `not_`, `or_`, and `and_`. It also defines `selftest::tristate_cc_tests` and several assertion macros used only when `CHECKING_P` is enabled.

## Control Flow
Each public operation is a switch over `m_value`. `as_string` maps the stored enum to `"UNKNOWN"`, `"TRUE"`, or `"FALSE"`. `not_` flips true and false while preserving unknown. `or_` and `and_` implement Kleene-style three-valued logic: unknown short-circuits to a definite result only when the other operand is strong enough to decide the expression (`unknown || true` becomes true, `unknown && false` becomes false). Invalid enum states call `gcc_unreachable`.

## Dependencies
The implementation depends on `system.h` for `gcc_unreachable`, `coretypes.h` for shared GCC base types, and `selftest.h` for checked-build unit tests. There are no heavyweight compiler data structure dependencies.

## Integration Points
This file is a leaf utility used by analyses that need to preserve uncertainty instead of forcing binary truth. The overloaded operators in the header route directly into these implementations, so any analysis code using `!`, `||`, or `&&` on `tristate` values ends up here.

## Risks
The logic is simple, but incorrect handling of `TS_UNKNOWN` would poison analyses that depend on conservative reasoning. The implementation assumes `m_value` is always one of the enum members; memory corruption or invalid construction would hit `gcc_unreachable`.

## Test/Build Signals
Checked builds run `test_ctors`, `test_and`, `test_or`, and `test_not` through `tristate_cc_tests`. Those selftests cover constructor behavior, string conversion, equality, and the full truth tables for the three logical operations. Outside checking builds, the main signal is compile success and downstream analysis correctness.
