# Research: sources/gcc/gcc/config/i386/mwaitxintrin.h

## Purpose
This header exposes AMD-style MONITORX/MWAITX intrinsics. It parallels `mwaitintrin.h` but targets the `mwaitx` extension.

## Important APIs/Data Structures
The public APIs are `_mm_monitorx` and `_mm_mwaitx`, wrapping `__builtin_ia32_monitorx` and `__builtin_ia32_mwaitx`. There are no custom data structures.

## Control Flow
Compile-time feature gating uses `__MWAITX__` and a temporary `#pragma GCC target("mwaitx")` block. After the inline wrappers are declared, the target state is restored if it was locally modified.

## Dependencies
The header depends on GCC builtins for the MWAITX instruction family and on the `__MWAITX__` feature macro. It is otherwise self-contained.

## Integration Points
It fits into the x86 intrinsic suite as the extension-specific sibling of `mwaitintrin.h`. Code that needs AMD wait extensions can include it directly or through larger intrinsic umbrellas if available.

## Risks
The API surface is small, but the extension itself is uncommon, so unsupported-hardware runtime failures are the main risk. Similarity to the standard MWAIT interface can also make accidental misuse more likely.

## Test/Build Signals
Compile coverage should validate declaration visibility and target pragma handling. Runtime tests require CPUs or emulators with MWAITX support.
