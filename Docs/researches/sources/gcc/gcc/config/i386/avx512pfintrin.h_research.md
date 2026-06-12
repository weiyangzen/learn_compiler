# Research: sources/gcc/gcc/config/i386/avx512pfintrin.h

## Purpose
This file no longer provides AVX-512PF intrinsics. Its sole purpose is to stop compilation and communicate that AVX-512PF support was removed starting with GCC 15.

## Important APIs and Data Structures
- There are no exported APIs, types, masks, wrappers, or helper macros.
- The only operative content is `#error "AVX512PF support has been removed since GCC 15."`

## Control Flow
- Preprocessing reaches the unconditional `#error` immediately and terminates compilation.
- There is no include guard, target gating, or fallback implementation because the file is intentionally non-usable.

## Dependencies
- No functional dependencies remain inside the file.
- Its only dependency is the C preprocessor's `#error` mechanism.

## Integration Points
- The file acts as a negative integration point inside the intrinsic include tree: any code path that still references AVX-512PF headers will fail fast.
- It is effectively a migration signal to users and to any umbrella header logic that might still expose the old path.

## Risks
- Any downstream codebase that still expects historical AVX-512PF intrinsics will fail at compile time until it is refactored or compatibility-shimmed elsewhere.
- Because the failure is unconditional, there is no transition path inside this header itself.

## Test/Build Signals
- The build signal is explicit and immediate: inclusion must fail with the removal message.
- That failure is the intended regression test for stale AVX-512PF references in the source tree.
