# Research: sources/gcc/gcc/config/i386/x86gprintrin.h

## Purpose
This header is GCC's umbrella for x86 intrinsics that can be exposed under a general-register-focused interface. It gathers many feature-specific headers and adds a small set of wrappers for instructions not covered elsewhere.

## Important APIs/Data Structures
- Global include contract: include `<ia32intrin.h>` first, then a long list of feature headers such as `adxintrin.h`, `bmiintrin.h`, `xsaveintrin.h`, and `xtestintrin.h`.
- Inline wrappers provided locally include `_wbinvd`, `_rdrand16_step`, `_rdrand32_step`, `_rdpid_u32`, FSGSBASE read/write helpers, `_rdrand64_step`, and PTWRITE helpers.
- Feature toggling is done with `#pragma GCC push_options`, `#pragma GCC target(...)`, and temporary macros like `__DISABLE_RDRND__`.

## Control Flow
The header first forces `general-regs-only` when the current compilation mode would otherwise expose FP/vector state. It then includes subordinate intrinsic headers, conditionally adds per-feature wrappers, and restores the prior target-option state with matching `pop_options` blocks. Architecture-specific branches gate 64-bit-only APIs.

## Dependencies
It depends on GCC builtin entry points such as `__builtin_ia32_rdrand32_step`, `__builtin_ia32_rdfsbase64`, and `__builtin_ia32_ptwrite32`. It also depends on the included intrinsic headers to supply the broader API surface and on predefined macros like `__x86_64__` and `__iamcu__`.

## Integration Points
`x86intrin.h` includes this header as its base general-purpose layer. Front-end users consume it as a public intrinsic interface, while the backend must keep the builtin names, feature strings, and target-option handling aligned with real instruction-set support.

## Risks
Because this is a public header, even small signature or gating mistakes break user code. The nested push/pop option structure also makes it easy to leak the wrong target state if edits are unbalanced, and feature wrappers must stay synchronized with backend builtin availability.

## Test/Build Signals
The strongest build signals are the direct `__builtin_ia32_*` calls and the `#error`-free inclusion path from public intrinsic headers. There is no runtime logic here; failures usually appear as header compile errors, missing builtin diagnostics, or wrong code generation when a target feature is or is not enabled.
