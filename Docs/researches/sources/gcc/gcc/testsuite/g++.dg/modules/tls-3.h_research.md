# Research: sources/gcc/gcc/testsuite/g++.dg/modules/tls-3.h

## Purpose
This file is a GCC testsuite artifact for C++ modules parsing, BMI dependency generation, and merge behavior. It uses `tls-3.h` to lock in a narrow regression scenario rather than provide reusable production logic.

## Important APIs/data structures
- Function or method bodies present: get_tla, get_tlb, get_instance, get_template_instance.
- Named classes/structs/enums/unions: test, test_template.
- Template machinery is part of the surface area, so parsing and instantiation behavior are part of the contract.

## Control flow
Top-level executable behavior is carried by get_tla, get_tlb, get_instance, get_template_instance. Control constructs exercised include 5 `return`.

## Dependencies
The file is nearly self-contained and depends mainly on the GCC testsuite harness plus any companion translation units that include or compile it.

## Integration points
The file is designed to be included by one or more driver translation units, so line-sensitive behavior depends on those includers as well as the header itself.

## Risks
The main risk is regression drift in a narrowly scoped testcase: small parser, mangler, or codegen changes may alter behavior without changing the file's local structure much.

## Test/build signals
Build/test signal summary: 42 lines, 937 bytes, header/include-style participation.
