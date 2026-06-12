# Research: sources/gcc/gcc/testsuite/g++.dg/coroutines/coro1-refs-and-ctors.h

## Purpose
This file is a GCC testsuite artifact for coroutine lowering, promise semantics, suspension, and resume/yield behavior. It uses `coro1-refs-and-ctors.h` to lock in a narrow regression scenario rather than provide reusable production logic.

## Important APIs/data structures
- Function or method bodies present: ~promise_type, get_return_object, initial_suspend, final_suspend, await_transform, yield_value, and 15 more.
- Named classes/structs/enums/unions: coro1, promise_type, suspend_never_prt, suspend_always_prt, suspend_always_intprt, suspend_always_longprtsq, and 2 more.
- Aliases and typedef-style names: handle_type.
- Template machinery is part of the surface area, so parsing and instantiation behavior are part of the contract.

## Control flow
Top-level executable behavior is carried by ~promise_type, get_return_object, initial_suspend, final_suspend, await_transform, yield_value, and 15 more. Control constructs exercised include 1 `if`, 1 `for`, 20 `return`.

## Dependencies
The file is nearly self-contained and depends mainly on the GCC testsuite harness plus any companion translation units that include or compile it.

## Integration points
The file is designed to be included by one or more driver translation units, so line-sensitive behavior depends on those includers as well as the header itself.

## Risks
The main risk is regression drift in a narrowly scoped testcase: small parser, mangler, or codegen changes may alter behavior without changing the file's local structure much.

## Test/build signals
Build/test signal summary: 147 lines, 4662 bytes, header/include-style participation.
