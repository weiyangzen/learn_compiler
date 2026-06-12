# Research: sources/gcc/gcc/config/i386/xsavecintrin.h

## Purpose
This header publishes the compacted XSAVE (`XSAVEC`) intrinsic wrappers for GCC's x86 intrinsic interface.

## Important APIs/Data Structures
- Inclusion is restricted to the `x86gprintrin.h` umbrella via a preprocessor `#error`.
- Exported APIs are `_xsavec(void *, long long)` and `_xsavec64(void *, long long)` on x86-64.
- Feature control uses `target("xsavec")` with `push_options`/`pop_options`.

## Control Flow
The header checks the include contract, enables XSAVEC if the translation unit does not already target it, defines the thin builtin wrappers, conditionally adds the 64-bit variant, and restores prior target options.

## Dependencies
It depends on backend builtins `__builtin_ia32_xsavec` and `__builtin_ia32_xsavec64`, plus architecture macros such as `__x86_64__`.

## Integration Points
`x86gprintrin.h` re-exports this file to user code. It is part of the public state-save intrinsic surface that must stay consistent with the backend's XSAVE instruction support.

## Risks
These intrinsics are low-level state-management entry points, so wrong signatures or gating would be serious API bugs. The header is small, but any mismatch between feature strings and builtin support causes immediate compile failures.

## Test/Build Signals
There is no standalone test code. The relevant signals are successful header compilation under both feature-enabled and auto-enabled paths, plus correct availability of `_xsavec64` only on 64-bit builds.
