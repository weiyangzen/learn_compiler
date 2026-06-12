# Research: sources/gcc/gcc/m2/mc-boot/GmcStack.h

## Purpose
`GmcStack.h` declares the opaque stack abstraction used by mc-boot utility code.

## Important APIs/Data Structures
- Opaque handle: `mcStack_stack`.
- Lifecycle: `mcStack_init` and `mcStack_kill`.
- Operations: `mcStack_push`, `mcStack_pop`, `mcStack_replace`, `mcStack_depth`, and `mcStack_access`.
- Stored values are untyped `void *`.

## Control Flow
The header declares the stack contract only. Callers allocate a stack, push opaque addresses, and later inspect or pop them using 1-based indexing semantics.

## Dependencies
It includes `GSYSTEM.h` plus the generated support layer; no container details leak through the interface.

## Integration Points
This contract gives other modules a reusable LIFO container without exposing `Indexing_Index` directly.

## Risks
Because it stores raw addresses, the interface cannot enforce payload lifetime or type safety. The documentation mentions `access(s, depth(s))` as the top-of-stack element, so callers must remember the 1-based convention.

## Test/Build Signals
Validation is primarily link-level against `GmcStack.cc` plus runtime tests for basic stack semantics.
