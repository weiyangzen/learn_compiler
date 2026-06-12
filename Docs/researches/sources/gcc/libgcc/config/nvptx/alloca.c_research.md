# Research: sources/gcc/libgcc/config/nvptx/alloca.c

## Purpose
This file provides a fake `alloca` fallback for NVPTX builds where real PTX dynamic stack allocation is unavailable.

## Important APIs/Data Structures
The exported symbol is `__GCC_nvptx__PTX_alloca_not_supported(__SIZE_TYPE__ size)`. It prints an error with `__builtin_printf` and terminates with `__builtin_abort`.

## Control Flow
The function never allocates memory. It ignores the requested size, emits a diagnostic, aborts, and returns `0` only as unreachable post-abort syntax.

## Dependencies
It depends only on compiler builtins for printing and aborting. No libc allocator or device runtime interface is used.

## Integration Points
GCC can link this symbol instead of failing at link time for `-mfake-ptx-alloca`, allowing programs that never actually execute `alloca` paths to run while preserving a hard failure if such a path is taken.

## Risks
This is intentionally a runtime trap, not an implementation. Any code path that really needs dynamic stack allocation will fail at runtime on device. The diagnostic path also assumes the target runtime can support `printf` and abort semantics.

## Test/Build Signals
Build success is the main objective: the unresolved symbol disappears. Runtime validation is a negative test where executing the symbol prints the diagnostic and aborts as intended.
