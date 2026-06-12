# Research: sources/gcc/gcc/testsuite/g++.dg/modules/tpl-friend-merge-1.cc

## Purpose
This file is a GCC testsuite artifact for C++ modules parsing, BMI dependency generation, and merge behavior. It uses `tpl-friend-merge-1.cc` to lock in a narrow regression scenario rather than provide reusable production logic.

## Important APIs/data structures
- Function or method bodies present: __istream_extract.

## Control flow
Top-level executable behavior is carried by __istream_extract. Statement-level flow is minimal, which is typical for a focused regression testcase.

## Dependencies
The file is nearly self-contained and depends mainly on the GCC testsuite harness plus any companion translation units that include or compile it.

## Integration points
The file participates directly as a translation unit in the GCC testsuite, with success defined by compilation, diagnostics, assembly shape, or runtime behavior recorded in `dg-*` directives.

## Risks
The main risk is regression drift in a narrowly scoped testcase: small parser, mangler, or codegen changes may alter behavior without changing the file's local structure much.

## Test/build signals
Build/test signal summary: 6 lines, 146 bytes, translation-unit style participation.
