# Research: sources/gcc/gcc/m2/mc-boot/GDynamicStrings.h
## Purpose
This header defines the public dynamic-string API used by generated Modula-2 code.

## Important APIs/Data Structures
It introduces the opaque handle `DynamicStrings_String` and declares the full constructor, mutation, query, debug, and allocation-scope API implemented in `GDynamicStrings.cc`.

## Control Flow
There is no executable control flow in the header. The main job is to freeze the ABI and comments for the generated runtime.

## Dependencies
It includes `config.h`, `system.h`, `stdbool.h`, the common `PROC` typedef block, and `GSYSTEM.h`.

## Integration Points
This header is the contract used by every consumer of dynamic strings. The implementation file supplies all semantics, including the unusual mark/garbage ownership model and `char *` caching.

## Risks
The API surface is large and low-level. Ownership rules for `KillString`, `Mark`, `string`, and allocation-scope functions are not self-evident from the types alone, so misuse is easy unless the caller also understands the implementation model.

## Test/Build Signals
The breadth of declarations and detailed comments show that this is a central runtime module. There are no inline asserts or compile-time compatibility checks in the header itself.
