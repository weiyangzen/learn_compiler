# Research: sources/gcc/gcc/m2/pge-boot/GSysStorage.h

## Purpose
This header declares the system-level storage API used by the gm2 runtime. It exposes the raw allocator interface that higher-level modules like `Storage` forward into.

## Important APIs/Data Structures
The exported routines are `SysStorage_ALLOCATE`, `SysStorage_DEALLOCATE`, `SysStorage_REALLOCATE`, `SysStorage_Available`, and `SysStorage_Init`. There are no public structs or opaque handles.

## Control Flow
The contract mirrors a manual allocator lifecycle: initialize the subsystem if needed, allocate or resize blocks, optionally query availability, and explicitly deallocate through pointer-to-pointer parameters. The comments note that `Init` is a placeholder on GNU/Linux but reserved for other targets.

## Dependencies
The header includes `GSYSTEM.h` and `stdbool.h`. Its interface is intentionally minimal and does not expose any direct libc dependency.

## Integration Points
This header is implemented by [GSysStorage.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/m2/pge-boot/GSysStorage.cc) and consumed by [GStorage.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/m2/pge-boot/GStorage.cc). It therefore anchors the runtime’s memory-management ABI.

## Risks
Because it exposes raw pointers and sizes directly, callers must already know exact allocation sizes and ownership rules. The comments promise pointer nulling and initialization semantics that only the implementation can enforce.

## Test/Build Signals
Compatibility testing should ensure callers and implementation agree on pointer semantics and size types. Runtime tests should exercise init, allocation, reallocation, availability, and deallocation paths together.
