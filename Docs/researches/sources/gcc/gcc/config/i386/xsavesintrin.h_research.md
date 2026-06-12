# Research: sources/gcc/gcc/config/i386/xsavesintrin.h

## Purpose
This header publishes the supervisor-state XSAVES/XRSTORS intrinsic wrappers for GCC's x86 intrinsic interface.

## Important APIs/Data Structures
- Public APIs are `_xsaves`, `_xrstors`, and on x86-64 `_xrstors64` and `_xsaves64`.
- Inclusion is limited to the `x86gprintrin.h` umbrella.
- Feature auto-enablement is done with `target("xsaves")`.

## Control Flow
The file follows the common GCC intrinsic-header pattern: include guard and include-path check, optional feature enablement, builtin wrappers, conditional 64-bit additions, then state restoration with `pop_options`.

## Dependencies
It depends on `__builtin_ia32_xsaves`, `__builtin_ia32_xrstors`, `__builtin_ia32_xsaves64`, and `__builtin_ia32_xrstors64`, plus `__x86_64__`.

## Integration Points
It is re-exported through `x86gprintrin.h` and serves low-level code that wants explicit access to supervisor-state save/restore instructions. Backend builtin support must match the public wrapper layer.

## Risks
Because these intrinsics touch architectural state, incorrect exposure is high-impact even though the header is small. The main failure modes are mis-gated 64-bit variants and builtin/header drift.

## Test/Build Signals
The file's quality signal is compile-time correctness under the umbrella header and proper conditional exposure of 64-bit entry points. There is no embedded runtime verification.
