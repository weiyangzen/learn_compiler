# Research: sources/gcc/libgcc/config/i386/heap-trampoline.c

## Purpose
Implements heap-allocated executable trampolines for nested functions on x86 and x86-64 when libc and executable-memory APIs are available. It manages executable pages of tiny machine-code stubs that load a static chain and jump to the nested function body.

## Important APIs/Data Structures
- Architecture-specific trampoline byte templates and overlay structs describe the emitted machine code.
- A thread-local control block tracks the current executable page and the number of free trampoline slots.
- Public hooks create and delete nested-function trampoline pointers.

## Control Flow
Trampoline creation lazily allocates an executable page, picks the next free slot, copies the instruction template, patches in the target function and static-chain pointer, flushes the instruction cache, and writes the resulting entry address to the destination pointer. Deletion returns slots to the current page and can unmap a page when it becomes fully free.

## Dependencies
Depends on `mmap`/`munmap`, executable page permissions, target calling-convention details, and macOS JIT write-protection hooks where applicable.

## Integration Points
This file is the x86 runtime implementation behind GCC nested-function trampoline support when heap trampolines are selected.

## Risks
Executable writable pages are a security-sensitive design choice, and the machine-code templates are tightly coupled to x86 ABI and CET details.

## Test/Build Signals
Build signal is successful compilation only when libc support is present. Runtime signal is repeated nested-function creation/execution/deletion on Linux and macOS.
