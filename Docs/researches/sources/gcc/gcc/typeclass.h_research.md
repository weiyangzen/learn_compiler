# Research: sources/gcc/gcc/typeclass.h

## Purpose
This header defines the numeric type-class taxonomy returned by GCC's `__builtin_classify_type` support. It is a compact shared enumeration used to categorize tree types consistently across front ends and middle-end helpers.

## Important APIs/Data Structures
The only data structure is enum `type_class`, with members such as `void_type_class`, `integer_type_class`, `pointer_type_class`, `record_type_class`, `vector_type_class`, and the sentinel `no_type_class = -1`.

## Control Flow
There is no executable control flow here. Client code computes a `type_class` elsewhere and uses these enum values for switch dispatch, diagnostics, or builtin lowering.

## Dependencies
The header is standalone and has no direct includes. That keeps it cheap to use from many parts of GCC that need the classification constants but not the full type system headers.

## Integration Points
The enum is part of the contract for `__builtin_classify_type` and similar logic that maps GCC tree nodes into broad language-visible categories. Because the numeric values are externally meaningful inside GCC, consumers depend on the enum order staying stable.

## Risks
Reordering or reinterpreting enum members can silently break builtin semantics, front-end expectations, or serialized assumptions in diagnostics and tests. Adding new classes must be coordinated with all switch sites that assume the existing closed set.

## Test/Build Signals
The practical signals are compile success and correct `__builtin_classify_type` behavior in language tests. There are no local tests in this header; regressions would surface in front-end builtin coverage rather than here directly.
