# Research: sources/gcc/gcc/d/dmd/target.h

## Purpose
Defines the target-description interface that gives the front-end target ABI, OS, CPU, floating-point, and runtime details needed for semantic validation and backend-aware lowering.

## Important APIs/data structures
Enums include `CPU` and target OS masks. `TargetC`, `TargetCPP`, and `TargetObjC` model C/C++/Objective-C ABI facts and helper methods. `Target` aggregates OS, pointer/real sizes, classinfo size, max static data, extension names, CPU flags, floating-point properties, cached `va_list` type, and APIs such as `_init`, `alignsize`, `fieldalign`, `va_listType`, vector capability queries, `systemLinkage`, `toArgTypes`, `isReturnOnStack`, `preferPassByRef`, `getTargetInfo`, `isCalleeDestroyingArgs`, and `addPredefinedGlobalIdentifiers`.

## Control flow
Compiler initialization populates `target` from `Param`. Semantic and lowering phases then consult it for ABI decisions: type alignment, linkage defaults, pass/return conventions, vector legality, runtime interop, and predefined target identifiers.

## Dependencies
Depends on `globals.h` and `tokens.h`, and forward-declares key declaration/type/statement classes.

## Integration points
Closely tied to `mtype.h` for type layout and function signatures, `mangle.h` via `TargetCPP`, `objc.h` through `TargetObjC`, and backend lowering such as `expr.cc`, which needs ABI-consistent behavior for calls and data layout.

## Risks
Target state is a central policy object with many ABI-sensitive branches. Any mismatch with the actual GCC backend target produces subtle call/layout bugs rather than simple compile failures.

## Test/build signals
Signals include correct target-specific mangling, vector support decisions, struct/class layout, argument/return ABI behavior, and target-defined predefined identifiers.
