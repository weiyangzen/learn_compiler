# Research: sources/gcc/gcc/config/i386/wbnoinvdintrin.h

## Purpose
This header exposes the `WBNOINVD` cache-management intrinsic for GCC's x86 GPR intrinsic family. It provides a single wrapper around the instruction that writes back modified cache lines without invalidating them.

## Important APIs/Data Structures
The only public API is `_wbnoinvd(void)`, which forwards directly to `__builtin_ia32_wbnoinvd()`. There are no additional data structures.

## Control Flow
The file enforces inclusion through `x86gprintrin.h`, conditionally enables `target("wbnoinvd")`, defines the inline wrapper, and then restores prior target options. No runtime control flow is present.

## Dependencies
Dependencies are the x86 GPR umbrella header, the `wbnoinvd` target feature, and backend support for the builtin.

## Integration Points
`sources/gcc/gcc/config/i386/x86gprintrin.h` includes this file. The wrapper integrates directly with backend code generation for the `WBNOINVD` instruction and is meant for low-level systems code.

## Risks
Although the wrapper is trivial, the instruction itself is privileged/architecture-sensitive enough that misuse can have system-level side effects or fault. The header does nothing beyond compile-time feature enabling.

## Test/Build Signals
The include guard and `target("wbnoinvd")` block are the key build markers. Execution testing requires an environment where the instruction is legal and observable; compile-only testing can at least verify builtin exposure and code generation.
