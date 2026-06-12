# Research: sources/gcc/gcc/m2/pge-boot/GSelective.h

## Purpose
This header exposes the Modula-2-facing API for descriptor selection and timeout management. It hides host socket and polling types behind opaque handles so generated code avoids direct POSIX type dependencies.

## Important APIs/Data Structures
`Selective_SetOfFd` and `Selective_Timeval` are both typedefed to `void *`. The header declares wrappers for select, timeval lifecycle and mutation, fd-set mutation and queries, `Selective_MaxFdsPlusOne`, raw char I/O, and `Selective_GetTimeOfDay`.

## Control Flow
The implied lifecycle is allocate a timeout or set object, mutate it through the helper calls, pass it to `Selective_Select`, then release it with the matching kill function. The API shape makes callers responsible for pairing init and kill correctly.

## Dependencies
It includes `config.h`, `system.h`, `stdbool.h`, and `GSYSTEM.h`. The `PROC` and linkage conventions come from the standard gm2 runtime header pattern.

## Integration Points
This header is the stable ABI layer over [GSelective.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/m2/pge-boot/GSelective.cc). Opaque handles let other gm2 modules compile even though the underlying storage is actually `fd_set *` and `struct timeval *`.

## Risks
The void-pointer abstraction hides concrete ownership and type rules, so misuse can survive compilation and fail only at runtime. Platform capability also depends on `HAVE_SELECT`, but the header itself does not communicate when the implementation will degrade to stubs.

## Test/Build Signals
Build success depends on C/C++ linkage compatibility and matching pointer-sized opaque types. Runtime tests need to validate correct behavior of both object lifecycle calls and the select wrapper on the target host.
