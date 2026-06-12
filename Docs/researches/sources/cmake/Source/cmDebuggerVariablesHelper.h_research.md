# Research: sources/cmake/Source/cmDebuggerVariablesHelper.h

## Purpose
Declares factory helpers that turn CMake runtime objects into debugger variable trees. It is a purely static utility class with overloads for many container and object shapes.

## Important APIs/Data Structures
The class provides `Create` for policy maps and stack frames plus many `CreateIfAny` overloads for lists, backtraced string ranges, sets, vectors, file sets, tests, targets, makefiles, and global generators. The return type is always `std::shared_ptr<cmDebuggerVariables>`.

## Control Flow
Callers select the overload matching the object they want to expose to the debugger. The implementation decides whether to create a node, return an empty pointer, or recursively construct subtrees.

## Dependencies
Uses forward declarations for many CMake runtime objects and includes `cmAlgorithms.h` and `cmPolicies.h` for relevant types. The header intentionally avoids embedding any of the heavy traversal logic.

## Integration Points
This is the adapter layer between internal CMake objects and the generic `cmDebuggerVariables` tree model. Debugger thread and scope code relies on it to populate meaningful variable views.

## Risks
The overload-heavy API is convenient but can become hard to maintain as more object types are added. Because return values may be null for empty inputs, callers must consistently handle optional subtrees.

## Test/Build Signals
Compile-time coverage is useful here because signature drift across many helper overloads would break users immediately. Functional tests belong in debugger variable-tree integration cases.
