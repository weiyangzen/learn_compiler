# Research: sources/gcc/gcc/m2/pge-boot/GStorage.h

## Purpose
This header declares the public Modula-2 storage interface for heap allocation, deallocation, resizing, and availability probing. It is the generic memory API that sits above `SysStorage`.

## Important APIs/Data Structures
The exports are `Storage_ALLOCATE`, `Storage_DEALLOCATE`, `Storage_REALLOCATE`, and `Storage_Available`. All operations pass or return plain pointers and booleans; there are no custom structs.

## Control Flow
The intended call pattern is allocate or reallocate through the module, later deallocate through the same interface, and optionally probe capacity first with `Storage_Available`. Ownership is caller-managed through the pointer-to-pointer parameters.

## Dependencies
The header includes `stdbool.h` and `GSYSTEM.h`. It follows the standard generated gm2 header pattern and carries descriptive comments from the Modula-2 source.

## Integration Points
This interface is implemented in [GStorage.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/m2/pge-boot/GStorage.cc) and ultimately backed by `SysStorage`. Other gm2 modules can include it without needing direct knowledge of the system allocator layer.

## Risks
The API exposes raw pointers and manual lifetime management, so misuse is easy and not type-safe. The comments describe semantics such as setting deallocated pointers to `NIL`, but that guarantee relies on the implementation underneath.

## Test/Build Signals
Build confidence comes from ABI consistency of pointer and boolean types. Runtime tests should verify `ALLOCATE`/`REALLOCATE`/`DEALLOCATE` semantics and the pointer-nulling behavior promised by the comments.
