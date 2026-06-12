# Research: sources/cmake/Utilities/cmcppdap/src/typeinfo.cpp

## Purpose
This file provides the out-of-line virtual destructor definition for `dap::TypeInfo`. It exists mainly to anchor the vtable and keep the type-erasure interface linkable across translation units.

## Important APIs/Data Structures
The only symbol defined here is `dap::TypeInfo::~TypeInfo()`. `TypeInfo` is the central runtime metadata abstraction used throughout cppdap for constructing, copying, serializing, and deserializing typed payloads.

## Control Flow
There is no real control flow beyond default destructor dispatch. Runtime use happens when derived `TypeInfo` instances are destroyed through base pointers, including generated protocol type descriptors and custom user-defined descriptors.

## Dependencies
It includes `dap/typeinfo.h` and depends on the broader type-erasure system, but contains no direct knowledge of serializers or protocol structs.

## Integration Points
Every file in this subset that works with `TypeInfo` relies on this translation unit for a complete polymorphic base. `typeof.cpp`, generated protocol files, and `session.cpp` all sit on top of the same abstraction.

## Risks
The implementation is intentionally minimal, so the main risk is accidental removal causing link errors or ODR issues. It provides no behavioral protection on its own.

## Test/Build Signals
The build itself is the primary signal: this file must be present for clean linkage of polymorphic `TypeInfo` users. `typeinfo_test.cpp` and session tests then exercise the abstraction behavior indirectly.
