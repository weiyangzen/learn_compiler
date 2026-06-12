# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c11-warning-3.c

## Purpose
This file is a GCC testsuite preprocessor regression case for `c11-warning-3.c`. Its primary harness contract is preprocess under DejaGnu. Inline options further shape the scenario with -std=c11 -Wc11-c23-compat.

## Important APIs/data structures
- The file keeps its API surface intentionally minimal and relies mostly on inline directives and spelling-sensitive source constructs.

## Control flow
Control flow is shallow and the testcase mainly triggers compiler behavior through declarations, expressions, or directives. There is little statement-level flow beyond one-shot setup or direct validation. Preprocessor cases encode most of their behavior in directive ordering and expected diagnostics rather than deep runtime branching.

## Dependencies
This file depends primarily on cpplib behavior, DejaGnu directive parsing, and in some cases sibling headers referenced by `#include`.

## Integration points
`dg-do` contributes preprocess. `dg-options` contributes -std=c11 -Wc11-c23-compat. `dg-warning` contributes example text, '#warning' before C23 is a GCC extension" "compat" { target *-*-*. The path `sources/gcc/gcc/testsuite/gcc.dg/cpp/c11-warning-3.c` participates in `gcc.dg/cpp`, where cpplib output, warnings, and pragma handling are validated from inline expectations.

## Risks
Expected diagnostics are part of the contract, so wording or location shifts can require testcase maintenance. Preprocessor tests are brittle around token spacing, macro expansion order, and warning text, so even benign cpplib refactors may change outcomes.

## Test/build signals
Build/test signal summary: 6 source lines, 262 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 2 `dg-warning` markers, cpplib diagnostic or preprocessing coverage.
