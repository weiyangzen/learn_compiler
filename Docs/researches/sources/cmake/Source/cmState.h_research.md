# Research: sources/cmake/Source/cmState.h
## Purpose
Declares the top-level configuration state object that CMake uses to track cache entries, properties, commands, enabled languages, directory snapshots, and environment-specific generator behavior.

## Important APIs/Data Structures
Important public types are `Role`, `TryCompile`, `Command`, and `BuiltinCommand`. The class exposes snapshot factories, cache/property APIs, command registration and lookup, generator/environment flag accessors, and dependency-provider hooks. The private section reveals the main internal stores: linked trees for directories, execution list files, policies, diagnostics, snapshots, and variable definitions.

## Control Flow
Most user-visible work flows through snapshot creation, command lookup, and global/cache property mutation. The class also centralizes role transitions such as project/script/help mode and holds generator booleans that influence downstream generation code.

## Dependencies
Depends on definitions, dependency provider types, property maps, linked trees, state detail structs, and many forward-declared CMake runtime classes.

## Integration Points
`cmState` is shared with `cmake`, `cmStateSnapshot`, directory state wrappers, cache management, and command execution. It is effectively the root object behind much of configure-time state.

## Risks
This is a very broad mutable interface with many hidden invariants in the implementation. The command system depends on lowercase naming rules, snapshots depend on linked-tree lifetimes, and raw-pointer or optional-member ownership is mostly external.

## Test/Build Signals
The deleted copy operations and wide interface surface are compile-time signals that the type is intended to be uniquely owned. Behavioral safety depends on configure-time tests covering cache I/O, command lookup, and scope transitions.
