# Research: sources/gcc/gcc/config/aarch64/arm_neon_sve_bridge.h

## Purpose
Provides the public AArch64 NEON/SVE bridge header. It exists mostly as a frontend contract: include the NEON and SVE umbrellas, then ask GCC to inject the real bridge type and intrinsic declarations with a target-specific pragma.

## Important APIs/Data Structures
`#include <arm_neon.h>`, `#include <arm_sve.h>`, and `#pragma GCC aarch64 "arm_neon_sve_bridge.h"` are the only functional interfaces. There are no user-visible structs or typedefs spelled out here.

## Control Flow
There is no runtime flow. Preprocessing enforces a single include guard, then the pragma delegates declaration synthesis to GCC's AArch64 frontend logic.

## Dependencies
Depends directly on the NEON and SVE public headers and implicitly on compiler support for the `#pragma GCC aarch64` hook.

## Integration Points
This header is part of GCC's Arm runtime header surface. It integrates with the compiler's built-in intrinsic machinery rather than a C implementation in the file itself.

## Risks
The file is intentionally tiny, so most behavior is hidden in compiler internals. If the pragma name and backend-generated declarations drift out of sync, users get missing or mismatched bridge intrinsics with little evidence in the header text.

## Test/Build Signals
Build correctness is mostly compile-time: the header must parse and the pragma must be recognized by AArch64-enabled GCC. Coverage typically comes from intrinsic compile tests that include this header and verify bridge builtin availability.
