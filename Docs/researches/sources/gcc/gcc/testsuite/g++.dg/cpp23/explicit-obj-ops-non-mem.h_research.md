# Research: sources/gcc/gcc/testsuite/g++.dg/cpp23/explicit-obj-ops-non-mem.h

## Purpose
This file is a GCC testsuite artifact for C++23 front-end behavior. It uses `explicit-obj-ops-non-mem.h` to lock in a narrow regression scenario rather than provide reusable production logic.

## Important APIs/data structures
- Named classes/structs/enums/unions: Value, LRef, RRef, ConstLRef, ConstRRef, Deduced, and 1 more.
- Preprocessor fixtures: MAKE_STRUCT_OPS, TEST_OPS, VALIDATE_RETURN_TYPES.
- Template machinery is part of the surface area, so parsing and instantiation behavior are part of the contract.

## Control flow
The file is primarily declarative; diagnostics or codegen are triggered by declarations, initializers, templates, or attributes rather than long function bodies. Control constructs exercised include 1 `for`, 80 `return`.

## Dependencies
The file is nearly self-contained and depends mainly on the GCC testsuite harness plus any companion translation units that include or compile it.

## Integration points
The file is designed to be included by one or more driver translation units, so line-sensitive behavior depends on those includers as well as the header itself.

## Risks
The main risk is regression drift in a narrowly scoped testcase: small parser, mangler, or codegen changes may alter behavior without changing the file's local structure much.

## Test/build signals
Build/test signal summary: 210 lines, 10712 bytes, header/include-style participation.
