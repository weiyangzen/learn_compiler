# Research: sources/gcc/gcc/m2/gm2-compiler/M2StackAddress.def

## Purpose
`M2StackAddress` provides a generic abstract stack for `ADDRESS`-sized values. It is a low-level utility intended for internal compiler bookkeeping where pointer-sized storage is needed.

## Important APIs/data structures
The abstract type is `StackOfAddress`. Lifecycle and mutation are standard stack operations: `InitStackAddress`, `KillStackAddress`, `PushAddress`, `PopAddress`, `PeepAddress`, `ReduceAddress`, `IsEmptyAddress`, and `NoOfItemsInStackAddress`.

## Control flow
Clients allocate a stack, push and pop addresses as analysis or code generation proceeds, optionally inspect deeper elements with `PeepAddress`, then destroy the stack and usually overwrite the handle with the returned `NIL`.

## Dependencies
The interface imports `SYSTEM.ADDRESS` and nothing else. That makes it intentionally generic and reusable across subsystems.

## Integration points
Any pass needing a private stack of pointer-like values can use this module. Given the rest of the codebase, likely consumers include parser helpers, temporary ownership stacks, and C interop support.

## Risks
The abstraction is intentionally weakly typed: `ADDRESS` can represent many things. Misinterpreting stack contents, peeping with the wrong depth, or forgetting to destroy stacks would create hard-to-trace bugs.

## Test/build signals
The module follows a standard abstract-stack contract, so validation is straightforward: LIFO behavior, correct depth counting, safe reduction, and `NIL` return from destruction.
