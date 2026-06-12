# Research: sources/gcc/gcc/config/mingw/winnt-stubs.cc

## Purpose
This file provides dummy implementations of Windows C++ import/export hooks for language configurations that need the symbols to link but do not provide C++-specific behavior.

## Important APIs/Data Structures
- `i386_pe_type_dllimport_p(tree)` always returns `false`.
- `i386_pe_type_dllexport_p(tree)` always returns `false`.
- `i386_pe_adjust_class_at_definition(tree)` is an empty function.

## Control Flow
There is no real control flow. Callers get safe no-op behavior rather than unresolved symbols when C++-specific Windows DLL handling is absent.

## Dependencies
- Only depends on core GCC headers for the `tree` type and target compilation context.

## Integration Points
- Satisfies the same symbol interface implemented substantively by `winnt-cxx.cc`.
- Lets non-C++ or reduced builds link target support without class-level DLL attribute propagation.

## Risks
- If these stubs are accidentally linked where full C++ semantics are required, DLL import/export behavior will silently degrade.

## Test/Build Signals
The key signal is successful linking of configurations that expect the hook symbols but intentionally do not enable the real C++ behavior.
