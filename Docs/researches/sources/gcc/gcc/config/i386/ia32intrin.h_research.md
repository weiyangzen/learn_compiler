# Research: sources/gcc/gcc/config/i386/ia32intrin.h

## Purpose
This header exposes low-level scalar x86 general-purpose intrinsics such as bit scans, byte swaps, CRC32, timestamp reads, rotates, and pause. It is an implementation header meant to be included via `x86gprintrin.h`, not directly.

## Important APIs/Data Structures
Important intrinsics include `__bsfd`, `__bsrd`, `__bswapd`, `__crc32b/w/d`, `__popcntd`, `__rdpmc`, `__rdtsc`, `__rdtscp`, `__rol*`, `__ror*`, and `__pause`, plus the 64-bit counterparts guarded by `__x86_64__`. The file also uses temporary feature-enabling blocks via `#pragma GCC target("crc32")` and `__DISABLE_CRC32__`.

## Control Flow
Each intrinsic is a thin inline wrapper around a builtin, so the main control flow is compile-time gating. The header refuses direct inclusion, disables CRC32 sections unless already enabled, and suppresses several instructions entirely under `__iamcu__`.

## Dependencies
It depends on `x86gprintrin.h` for proper inclusion context and on GCC builtins such as `__builtin_ia32_rdtsc`, `__builtin_ctz`, and `__builtin_popcount`. The available interface also depends on target macros like `__CRC32__`, `__x86_64__`, and `__iamcu__`.

## Integration Points
Higher-level x86 intrinsic umbrellas pull this file in to expose scalar CPU instructions to C/C++ code. Backend builtin support, target feature flags, and front-end inlining all have to agree for these wrappers to compile correctly.

## Risks
The header intentionally hides instruction availability behind target pragmas, so misuse in unsupported environments can still compile but generate code that traps on older hardware. The `__iamcu__` exclusions are especially important because they remove instructions that are not part of that psABI’s expected environment.

## Test/Build Signals
Build signals are compile tests for direct-inclusion errors, target-feature toggling, and 32/64-bit overload visibility. Runtime validation usually comes from instruction-level tests for CRC32, RDTSCP, POPCNT, and rotate semantics.
