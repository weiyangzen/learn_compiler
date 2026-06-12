# Research: sources/gcc/libga68/libga68.c

## Purpose
This file is the runtime entry shim for Algol 68 programs linked against `libga68`. It captures process arguments, initializes the runtime heap, and then transfers control to the compiler-generated Algol 68 main procedure.

## Important APIs/Data Structures
Its key globals are `_libga68_argc` and `_libga68_argv`, which back the POSIX prelude accessors. The main integration point is the undefined external `void __algol68_main(void)`, which must be supplied by compiled Algol 68 code.

## Control Flow
`main` stores `argc` and `argv` into globals, calls `_libga68_init_heap`, invokes `__algol68_main`, and returns `EXIT_SUCCESS`. There is no error recovery path; fatal startup failures are expected to abort through the allocator layer.

## Dependencies
It depends on `ga68.h`, `<stdlib.h>`, and whichever allocation backend `ga68-alloc.c` selects. It also depends on the linker resolving `__algol68_main`.

## Integration Points
`ga68-posix.c` reads the saved process arguments from this file’s globals. The file is effectively the bridge between the host C runtime ABI and the Algol 68 runtime/compiled program ABI.

## Risks
If `__algol68_main` is missing, link failure is immediate. The global argument storage is process-wide and unsynchronized, which is fine for startup but assumes a single main program model.

## Test/Build Signals
The strongest signal is successful linkage of an Algol 68 program that defines `__algol68_main`. Runtime checks should confirm that `posix argc`/`argv` see the stored arguments and that GC-backed heaps are initialized before user code allocates.
