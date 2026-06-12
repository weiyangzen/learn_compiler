# Research: sources/gcc/gcc/config/i386/xtestintrin.h

## Purpose
This header exposes the `_xtest()` intrinsic, which reports whether execution is currently inside an RTM or HLE transactional region.

## Important APIs/Data Structures
- It exports a single inline function: `_xtest(void)`.
- Inclusion is restricted to `<x86gprintrin.h>`.
- Feature gating uses `target("rtm")` and the temporary `__DISABLE_RTM__` marker.

## Control Flow
The preprocessor enforces the umbrella-header contract, conditionally enables RTM support, defines `_xtest()` as a one-line wrapper around `__builtin_ia32_xtest()`, and then restores the previous target options.

## Dependencies
It depends on the RTM builtin, x86 feature-string support, and the umbrella header arrangement used by GCC's public intrinsic stack.

## Integration Points
This file is one leaf in the `x86gprintrin.h` include tree and provides the public frontend entry point for the RTM `XTEST` instruction.

## Risks
The surface is tiny, but transactional-memory intrinsics are feature-sensitive. Wrong gating or wrong inclusion policy would make `_xtest()` appear on unsupported targets or disappear where users expect it.

## Test/Build Signals
The file is validated by successful compilation of `_xtest()` users under RTM-enabled and auto-enabled builds. There is no local runtime test logic.
