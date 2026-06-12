# Research: sources/gcc/gcc/config/aarch64/arm_acle.h

## Purpose
This header exposes the non-NEON AArch64 ACLE intrinsic surface for GCC users. It wraps AArch64-specific builtins and a few pure C operations in always-inline functions and macros so source code can request architectural instructions through standardized ACLE spellings.

## Important APIs/Data Structures
The file includes `<stdint.h>` and `<stddef.h>`, applies `#pragma GCC aarch64 "arm_acle.h"`, and opens `extern "C"` for C++ compatibility. There are no complex structs; the API surface is almost entirely inline wrappers and constant macros.

`_GCC_ARM_ACLE_ROR_FN` generates the rotate-right helpers `__ror`, `__rorl`, and `__rorll`. These are implemented in C using type width and modulo rotation rather than through a direct builtin.

`_GCC_ARM_ACLE_DATA_FN` generates wrappers for count-leading-zero/sign-bit, byte-reverse, and bit-reverse operations: `__clz*`, `__cls*`, `__rev16*`, `__rbit*`, `__revsh`, `__rev`, and `__revll`. `__revl` dispatches between `__rev` and `__revll` based on `sizeof(unsigned long)`.

Floating-point wrappers include `__sqrt`, `__sqrtf`, `__fma`, and `__fmaf`.

Extension-gated wrappers are introduced with `#pragma GCC target` blocks:

- `+jscvt`: `__jcvt`
- `+frintts`: `__rint32z[f]`, `__rint64z[f]`, `__rint32x[f]`, `__rint64x[f]`
- `+nothing`: `_CHKFEAT_GCS`, `__chkfeat`, `__gcspr`, `__gcspopm`, `__gcsss`
- `+crc`: CRC intrinsics `__crc32*` and `__crc32c*`
- `+rng`: `__rndr`, `__rndrrs`
- `+d128`: `__arm_rsr128`, `__arm_wsr128`

System-register access macros form another major API family: `__arm_rsr`, `__arm_rsrp`, `__arm_rsr64`, `__arm_rsrf`, `__arm_rsrf64`, and the matching `__arm_wsr*` forms. `data512_t` aliases `__arm_data512_t`.

TME failure masks `_TMFAILURE_*` provide constant definitions for transactional memory result decoding, although this header does not define the TME operations themselves.

## Control Flow
Most wrappers have trivial control flow: they forward arguments directly to a matching GCC builtin and rely on inlining so the call disappears before code generation.

The notable exception is rotate-right. `__ror*` computes bit width, reduces the rotate count modulo that width, then combines right- and left-shifts. `__revl` also contains a size-based branch to choose 32-bit or 64-bit byte reversal on targets where `unsigned long` width varies.

Feature-sensitive control flow is handled at compile time rather than runtime. `#pragma GCC push_options` / `#pragma GCC target(...)` temporarily enable the architectural extension required by a block of wrappers, then `#pragma GCC pop_options` restores the prior state.

`__chkfeat` is conceptually special because it performs a feature-check operation through `__builtin_aarch64_chkfeat` and XORs the result with the requested bitmask before returning it, encoding success/failure through the architectural contract of the builtin.

## Dependencies
The header depends on GCC recognizing the AArch64-specific builtins used throughout, such as `__builtin_aarch64_jcvtzs`, `__builtin_aarch64_chkfeat`, `__builtin_aarch64_crc32*`, `__builtin_aarch64_rndr`, and the system-register builtins.

It also depends on pragma-based per-function target option support. Without correct handling of `#pragma GCC target`, users could see either missing-instruction errors or incorrect unconditional exposure of extension-specific intrinsics.

Standard integer and size types come from `<stdint.h>` and `<stddef.h>`. C++ linkage stability depends on the `extern "C"` guards.

## Integration Points
This file is a public compiler-provided header consumed directly by user code that includes Arm ACLE intrinsics.

The wrappers integrate with GCC's builtin expansion layer: each intrinsic name is effectively a stable user-facing alias for one backend-recognized builtin or one architecture-constrained operation.

System-register macros connect user code to backend parsing of register-name strings, which means this header is also an interface boundary between C/C++ source and assembler-level architectural registers.

Feature checks like `__chkfeat` and guarded-control-stack helpers connect user-level ACLE source to newer architectural extensions such as GCS and D128 without requiring users to hand-write inline assembly.

## Risks
The header's correctness depends on exact builtin-to-ACLE mapping. A wrong builtin name, wrong type, or wrong target pragma would compile but lower to the wrong instruction sequence or require the wrong architectural extension.

The rotate helpers are implemented manually. While simple, they rely on modulo normalization to avoid undefined shifts; changes here could reintroduce shift-by-width bugs.

The system-register macros are lightly typed because the register is named by a string-like token. Misuse is therefore easy at the call site, and diagnostics depend heavily on backend validation.

Because many APIs are extension-gated through pragmas, refactors that move code across pragma regions or change the target strings can silently widen or narrow availability.

## Test/Build Signals
Useful build signals are successful preprocessing and compilation of ACLE test cases that include this header under C and C++ modes.

Important regression tests would cover each pragma-gated block separately: JSCVT, FRINTTS rounding intrinsics, CRC, RNG, GCS, and D128 register access.

Assembly-oriented tests matter because many wrappers are one-line builtin forwards. The strongest signal is that each intrinsic expands to the expected architectural instruction only when the relevant extension is enabled.
