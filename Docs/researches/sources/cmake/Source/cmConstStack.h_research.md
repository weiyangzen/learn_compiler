# Research: sources/cmake/Source/cmConstStack.h

## Purpose
Defines a CRTP base template for immutable stack-like value objects backed by shared ownership. It gives derived stack types value semantics while avoiding deep copies by chaining shared `Entry` nodes.

## Important APIs And Data Structures
The template parameters are the stored value type `T` and the derived stack type `Stack`. Public API is minimal: default construction, `Push(T)`, `Pop()`, `Top()`, and `Empty()`. Internally, a `std::shared_ptr<Entry const>` named `TopEntry` represents the current persistent-stack node, and protected constructors allow the derived CRTP type to wrap parent pointers and top nodes.

## Control Flow
Although the implementation is not in this file, the API implies classic persistent-stack behavior: `Push` returns a new stack object sharing the old prefix, `Pop` returns a new stack with the prior node exposed, and `Top`/`Empty` inspect the current shared node. The derived type is expected to provide the concrete return type through CRTP.

## Dependencies
Only `std::shared_ptr` and the local configuration header are included. All behavior is template-based and header-defined in concept, even though the bodies are not shown in this file.

## Integration Points
The class is a reusable low-level utility for other CMake stack-like context objects that need cheap copies and immutable semantics. The comment explicitly frames it as a base class rather than a standalone container.

## Risks
This file declares but does not define the methods, so consumers depend on definitions being available elsewhere in the translation unit chain. The API also relies on callers honoring preconditions: `Pop()` requires a prior `Push()`, and `Top()` requires a non-empty stack.

## Test/Build Signals
Compile-time use will quickly expose missing definitions or incorrect CRTP wiring. Runtime correctness depends on preserving stack immutability and precondition discipline, so tests should focus on copy sharing, push/pop symmetry, and empty-stack behavior.
