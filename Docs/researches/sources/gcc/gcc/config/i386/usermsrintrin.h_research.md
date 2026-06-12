# Research: sources/gcc/gcc/config/i386/usermsrintrin.h

## Purpose
This header exposes user-mode MSR read/write intrinsics for x86-64 in GCC's x86 GPR intrinsic family. It gives code a direct interface to the `usermsr` ISA feature through typed wrappers.

## Important APIs/Data Structures
The exported APIs are `_urdmsr` and `_uwrmsr`. `_urdmsr` returns an `unsigned long long` value read from the MSR identified by its argument, while `_uwrmsr` writes an `unsigned long long` value to the specified MSR. Both are thin wrappers over `__builtin_ia32_urdmsr` and `__builtin_ia32_uwrmsr`.

## Control Flow
The file is entirely gated by `__x86_64__`. Within that scope, it conditionally enables `target("usermsr")`, defines the wrappers, and restores target options afterward. There is no runtime decision logic.

## Dependencies
Dependencies are `x86gprintrin.h`, x86-64 mode, the `usermsr` target feature, and backend support for the user-MSR builtins.

## Integration Points
`sources/gcc/gcc/config/i386/x86gprintrin.h` includes this file, so the intrinsics become part of GCC's consolidated GPR-oriented x86 intrinsic surface. Actual correctness still depends on platform support for user-accessible MSRs.

## Risks
These operations are inherently privileged/architecture-sensitive even when exposed as a user feature. Misuse can fault at runtime or interact badly with OS policy. Since the wrappers are trivial, the main risk is incorrect assumptions by callers about availability and permitted MSR indices.

## Test/Build Signals
The `__x86_64__` guard and `target("usermsr")` pragma block are the primary build signals. Execution tests need appropriate hardware and OS support; compile-only coverage can at least verify builtin exposure and correct exclusion on 32-bit builds.
