# Research: sources/gcc/gcc/ada/types.h

## Purpose
This header defines host-independent core types and identifier ranges used throughout the GNAT Ada compiler. It is a foundational ABI contract between Ada compiler packages and C/C++ helper code.

## Important APIs/data structures
- Scalar aliases include `Boolean`, `Int`, `Nat`, `Node_Id`, `String_Id`, `Uint`, `Ureal`, `Name_Id`, `Source_Ptr`, and many related IDs.
- `String_Template` and `String_Pointer` encode Ada fat-pointer layout for strings.
- Range macros and `SUBTYPE` invocations define numeric partitions for lists, nodes, names, strings, universal integers, and universal reals.
- Enumerated forward declarations such as `Node_Kind`, `Entity_Kind`, and `Convention_Id` let other headers share opaque compiler enums.
- The header also declares runtime exception codes and layout-sensitive constants like `Slot_Size`.

## Control flow
- There is no runtime control flow. The meaningful behavior is in the numeric partitioning of ID spaces and the alignment attributes that preserve Ada/C ABI compatibility.

## Dependencies
- Assumes support macros such as `SUBTYPE` and surrounding compiler declarations are available from including context.
- Must remain synchronized with Ada package `Types`.

## Integration points
- Widely included by other Ada compiler bridge headers such as `stringt.h`, `uintp.h`, and `urealp.h`.
- Provides the shared vocabulary for tree nodes, source positions, names, strings, and multi-precision numeric handles.

## Risks
- Almost any drift from Ada-side definitions would cascade into compiler corruption because IDs and table ranges are global invariants.
- The numeric partitions are large and partly architecture-commented; accidental edits could overlap ranges or invalidate sentinel values.
- Alignment attributes on fat pointers are ABI-sensitive and easy to break with refactoring.

## Test/build signals
- Header-only, but effectively validated by the entire Ada compiler build because many components depend on these definitions.
- Static assertions such as `Slot_Size == 32` provide a small amount of compile-time validation.
