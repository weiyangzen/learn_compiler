# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/pragma-float-const-decimal64-1.c

## Purpose
N1312 7.1.1: The FLOAT_CONST_DECIMAL64 pragma.

## Important APIs/Data Structures
- Functions/helpers: f1, f2, f3
- Pragmas/directives exercised: #pragma STDC FLOAT_CONST_DECIMAL64 ON, #pragma STDC FLOAT_CONST_DECIMAL64 OFF, #pragma STDC FLOAT_CONST_DECIMAL64 DEFAULT

## Control Flow
Minimal compile-time test with no meaningful runtime logic; coverage comes from successful translation of the declarations and expressions in this file.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: -Wall.

## Integration Points
- Covers the parser and pragma-state machinery behind `#pragma STDC FLOAT_CONST_DECIMAL64`, including `_Pragma` handling and state scoping.

## Risks
- The file usually targets a narrow regression window, so small front-end or middle-end changes can reintroduce the historical bug with little surrounding context.
- Minimal tests intentionally underspecify unrelated behavior; they are good tripwires but not broad semantic coverage.

## Test/Build Signals
- Harness action: compile }.
- Active options: -Wall.
