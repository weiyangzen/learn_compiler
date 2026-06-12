# Research: sources/gcc/gcc/config/i386/lwpintrin.h

## Purpose
This header exposes AMD Lightweight Profiling intrinsics through inline wrappers and macros. It is an implementation header that must be reached through `x86gprintrin.h`.

## Important APIs/Data Structures
The exported APIs are `__llwpcb`, `__slwpcb`, `__lwpval32`, `__lwpval64`, `__lwpins32`, and `__lwpins64`. The file uses builtin-backed wrappers under optimization and falls back to macros when `__OPTIMIZE__` is not set, which preserves access to immediate-style builtins.

## Control Flow
Direct inclusion is rejected unless the general-purpose intrinsic umbrella is already active. If `__LWP__` is not enabled, the header temporarily pushes `#pragma GCC target("lwp")`; then the optimized versus non-optimized branches determine whether the public entry points are inline functions or macros.

## Dependencies
It depends on `x86gprintrin.h`, target macro `__LWP__`, and GCC builtins such as `__builtin_ia32_lwpval32` and `__builtin_ia32_lwpins64`. The 64-bit forms also depend on `__x86_64__`.

## Integration Points
The header is part of GCC’s scalar x86 intrinsic surface for profiling-related instructions. It integrates with backend builtin lowering and with compilation modes that require constant/immediate-friendly macro forms.

## Risks
The split between inline functions and macros can create subtle differences in diagnostics and constant-handling behavior. Since LWP is niche and hardware-specific, regressions may hide unless dedicated target-feature tests are kept alive.

## Test/Build Signals
Compile tests should cover direct-inclusion failure, optimized versus non-optimized entry-point shapes, and 32/64-bit visibility. Runtime validation requires hardware or emulator support for LWP instructions.
