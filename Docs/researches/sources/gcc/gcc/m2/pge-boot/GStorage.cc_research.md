# Research: sources/gcc/gcc/m2/pge-boot/GStorage.cc

## Purpose
This file provides the user-facing storage API as a thin forwarding layer over `SysStorage`. It separates generic allocation calls from the lower-level system storage implementation.

## Important APIs/Data Structures
The exported functions are `Storage_ALLOCATE`, `Storage_DEALLOCATE`, `Storage_REALLOCATE`, and `Storage_Available`. No data structures or local state are introduced here.

## Control Flow
Every public function immediately delegates to the corresponding `SysStorage_*` routine and returns its result if applicable. Module init and fini hooks are present but empty.

## Dependencies
The only real dependency is [GSysStorage.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/m2/pge-boot/GSysStorage.h), which supplies the actual allocator behavior. This unit does not call libc directly.

## Integration Points
Higher-level gm2 code can depend on `Storage_*` while the runtime centralizes policy in `SysStorage_*`. That keeps the public module stable even if low-level allocation logic changes.

## Risks
There is no additional validation, tracing, or ownership logic here, so all failure modes propagate directly from `SysStorage`. The facade can also obscure the fact that allocation policy is elsewhere when debugging memory behavior.

## Test/Build Signals
Tests for this file are mostly integration tests with `SysStorage`, because isolated unit testing would just confirm forwarding. Successful linking also requires the `SysStorage_*` symbols to remain ABI-compatible.
