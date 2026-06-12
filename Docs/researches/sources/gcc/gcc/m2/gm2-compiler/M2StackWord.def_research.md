# Research: sources/gcc/gcc/m2/gm2-compiler/M2StackWord.def

## Purpose
`M2StackWord` is a generic abstract stack for `WORD`-sized values. It is the integer-sized counterpart to `M2StackAddress` and is likely used heavily by parser and IR helper code.

## Important APIs/data structures
The abstract type is `StackOfWord`. The API includes `InitStackWord`, `KillStackWord`, `PushWord`, `PopWord`, `PeepWord`, `ReduceWord`, `RemoveTop`, `IsEmptyWord`, and `NoOfItemsInStackWord`.

## Control flow
Clients allocate a stack, push `WORD` payloads as they build or analyze structures, inspect or shrink the stack as needed, and destroy it when done. `RemoveTop` provides a convenience path for discarding one element without reading it.

## Dependencies
The only explicit dependency is `SYSTEM.WORD`, keeping the module generic and low-level.

## Integration points
This module is a likely dependency for expression stacks, quad builder temporaries, parser semantic stacks, and any subsystem that wants abstract LIFO storage without exposing a concrete implementation.

## Risks
Like `M2StackAddress`, the abstraction trades type safety for reuse. Wrong assumptions about what a stored `WORD` represents can create subtle cross-module bugs, and stack depth misuse can silently scramble higher-level builders.

## Test/build signals
The presence of both `ReduceWord` and `RemoveTop` suggests this stack is used in performance-sensitive parsing/building code. Validation should cover LIFO semantics, peeking depth, reduction behavior, and empty-stack handling.
