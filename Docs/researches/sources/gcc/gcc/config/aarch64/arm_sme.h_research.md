# Research: sources/gcc/gcc/config/aarch64/arm_sme.h

## Purpose
Defines the public AArch64 SME umbrella header. It layers SME-specific compiler-generated declarations and a small set of explicitly declared streaming-compatible helper functions on top of `arm_sve.h`.

## Important APIs/Data Structures
The file includes `arm_sve.h`, triggers `#pragma GCC aarch64 "arm_sme.h"`, and declares `__arm_za_disable`, `__arm_sc_memcpy`, `__arm_sc_memmove`, `__arm_sc_memset`, and `__arm_sc_memchr` with `__arm_streaming_compatible`.

## Control Flow
No runtime logic is implemented here. Preprocessing includes the SVE contract first, then the pragma instructs GCC to synthesize SME intrinsics and types, while the explicit helper prototypes expose streaming-safe library entry points.

## Dependencies
Depends directly on `arm_sve.h` and on compiler support for SME attributes such as `__arm_streaming_compatible`.

## Integration Points
This is part of GCC's public Arm runtime header set. It integrates with compiler intrinsic generation, Arm streaming mode semantics, and library implementations that provide the `__arm_sc_*` routines.

## Risks
The explicit prototypes and compiler-generated declarations must agree on attributes and calling conventions. Streaming-mode helper declarations are especially sensitive because attribute mismatches can become ABI or codegen bugs.

## Test/Build Signals
Expected signals are compile tests for SME headers, ZA state helpers, and streaming-compatible builtins. Successful parsing on non-SME toolchains also matters because unsupported configurations should fail in predictable ways.
