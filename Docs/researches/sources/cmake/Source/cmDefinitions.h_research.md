# Research: sources/cmake/Source/cmDefinitions.h

## Purpose
Defines the data structure used to store one scope of CMake variable definitions and to search through a linked stack of parent scopes.

## Important APIs/Data Structures
- `cmDefinitions` with static stack-oriented operations `Get`, `Raise`, `HasKey`, `ClosureKeys`, and `MakeClosure`.
- Member mutators `Set` and `Unset`.
- Internal `Def` structure stores a `cm::String` that may be empty to represent explicit unsetting.
- `StackIter` is a `cmLinkedTree<cmDefinitions>::iterator`, which is the core scope-navigation type.

## Control Flow
The contract encoded in comments is that sets are always local, gets search parent scopes transitively, and raised results may be saved locally. Closure helpers turn a stack range into a flattened environment view.

## Dependencies
Depends on `cmLinkedTree`, `cmString.hxx`, `cmValue`, and unordered containers. The interface uses `cm::string_view` for efficient assignment.

## Integration Points
Higher-level scope managers can embed `cmDefinitions` nodes inside a linked tree and use the static APIs to evaluate variables without manually traversing parents.

## Risks
Because unset state is represented by a value object with no payload rather than by erasing keys, callers must distinguish between "never set" and "explicitly unset". The stack-iterator abstraction also means correctness depends on callers providing a valid contiguous scope path.

## Test/Build Signals
Header-level signals are the explicit semantics in comments and the narrow mutator surface. Runtime tests should focus on parent-scope lookup, unset masking, and closure flattening.
