# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/arith-3.c

## Purpose
This file is a GCC testsuite preprocessor regression case for `arith-3.c`. Its primary harness contract is preprocess under DejaGnu. The visible executable or macro entry surface centers on Copyright, APPEND2, APPEND, TARG_PART_BITS, TARG_MIN. Inline options further shape the scenario with -std=c99 -fshow-column.

## Important APIs/data structures
- Function-like entry points or invoked helpers: Copyright, APPEND2, APPEND, TARG_PART_BITS, TARG_MIN.
- Preprocessor fixtures: APPEND2, APPEND, TARGET_UTYPE_MAX, TARG_PRECISION, MAX_INT, MAX_UINT, and 27 more.

## Control flow
Interesting behavior is reached through Copyright, APPEND2, APPEND, TARG_PART_BITS, TARG_MIN. Visible control constructs include 74 `if`, 1 `for`. The source also contains 1 `case` labels. Preprocessor cases encode most of their behavior in directive ordering and expected diagnostics rather than deep runtime branching.

## Dependencies
Direct includes: <limits.h>. This file depends primarily on cpplib behavior, DejaGnu directive parsing, and in some cases sibling headers referenced by `#include`.

## Integration points
`dg-do` contributes preprocess. `dg-options` contributes -std=c99 -fshow-column. `dg-warning` contributes so large, too large, overflow. `dg-error` contributes 13:division by zero. `dg-bogus` contributes so large, too large, error, overflow. The path `sources/gcc/gcc/testsuite/gcc.dg/cpp/arith-3.c` participates in `gcc.dg/cpp`, where cpplib output, warnings, and pragma handling are validated from inline expectations.

## Risks
Expected diagnostics are part of the contract, so wording or location shifts can require testcase maintenance. Preprocessor tests are brittle around token spacing, macro expansion order, and warning text, so even benign cpplib refactors may change outcomes.

## Test/build signals
Build/test signal summary: 447 source lines, 12489 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 19 `dg-warning` markers, 2 `dg-error` markers, 103 `dg-bogus` markers, cpplib diagnostic or preprocessing coverage.
