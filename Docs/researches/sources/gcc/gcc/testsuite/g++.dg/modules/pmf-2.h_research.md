# Research: sources/gcc/gcc/testsuite/g++.dg/modules/pmf-2.h

## Purpose
This file is a GCC testsuite artifact for C++ modules parsing, BMI dependency generation, and merge behavior. It uses `pmf-2.h` to lock in a narrow regression scenario rather than provide reusable production logic.

## Important APIs/data structures
- Function or method bodies present: forward, __invoke, _M_set_result.
- Named classes/structs/enums/unions: remove_reference, _State_baseV2.
- Aliases and typedef-style names: FOO.
- Template machinery is part of the surface area, so parsing and instantiation behavior are part of the contract.

## Control flow
Top-level executable behavior is carried by forward, __invoke, _M_set_result. Statement-level flow is minimal, which is typical for a focused regression testcase.

## Dependencies
The file is nearly self-contained and depends mainly on the GCC testsuite harness plus any companion translation units that include or compile it.

## Integration points
The file is designed to be included by one or more driver translation units, so line-sensitive behavior depends on those includers as well as the header itself.

## Risks
The main risk is regression drift in a narrowly scoped testcase: small parser, mangler, or codegen changes may alter behavior without changing the file's local structure much.

## Test/build signals
Build/test signal summary: 26 lines, 394 bytes, header/include-style participation.
