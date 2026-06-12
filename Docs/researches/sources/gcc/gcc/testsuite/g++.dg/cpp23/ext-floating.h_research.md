# Research: sources/gcc/gcc/testsuite/g++.dg/cpp23/ext-floating.h

## Purpose
This file is a GCC testsuite artifact for C++23 front-end behavior. It uses `ext-floating.h` to lock in a narrow regression scenario rather than provide reusable production logic.

## Important APIs/data structures
- Named classes/structs/enums/unions: integral_constant, is_same, T, U.
- Aliases and typedef-style names: false_type, true_type, float16_t, float32_t, float64_t, float128_t, and 1 more.
- Template machinery is part of the surface area, so parsing and instantiation behavior are part of the contract.

## Control flow
The file is primarily declarative; diagnostics or codegen are triggered by declarations, initializers, templates, or attributes rather than long function bodies. Statement-level flow is minimal, which is typical for a focused regression testcase.

## Dependencies
The file is nearly self-contained and depends mainly on the GCC testsuite harness plus any companion translation units that include or compile it.

## Integration points
The file is designed to be included by one or more driver translation units, so line-sensitive behavior depends on those includers as well as the header itself.

## Risks
The main risk is regression drift in a narrowly scoped testcase: small parser, mangler, or codegen changes may alter behavior without changing the file's local structure much.

## Test/build signals
Build/test signal summary: 29 lines, 773 bytes, header/include-style participation.
