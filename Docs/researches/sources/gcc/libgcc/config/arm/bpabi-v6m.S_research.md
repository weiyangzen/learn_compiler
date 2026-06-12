# Research: sources/gcc/libgcc/config/arm/bpabi-v6m.S

## Purpose
Implements miscellaneous BPABI helper routines for Thumb-1-only ARM variants such as ARMv6-M and ARMv8-M Baseline. It provides comparison wrappers, 64-bit divide/mod helpers, and floating comparison adapters under `__aeabi_*` names.

## Important APIs/Data Structures
Exports helpers including `aeabi_lcmp`, `aeabi_ulcmp`, `aeabi_ldivmod`, `aeabi_uldivmod`, `aeabi_frsub`, `aeabi_drsub`, `aeabi_cfrcmple`, `aeabi_cfcmpeq`, `aeabi_fcmpeq`, `aeabi_fcmp{lt,le,gt,ge}`, `aeabi_cdcmple`, `aeabi_cdcmpeq`, `aeabi_dcmpeq`, and `aeabi_dcmp{lt,le,gt,ge}`. The `test_div_by_zero` macro is the central structural component for the divide/mod helpers.

## Control Flow
Comparison helpers either compare directly in assembly or call lower-level libgcc compare functions and translate their integer results into BPABI-required boolean or flag semantics. The divide/mod routines first run `test_div_by_zero`, then build stack state appropriate for `__gnu_ldivmod_helper` or `__udivmoddi4`, call through, and restore quotient/remainder results to BPABI return registers.

## Dependencies
Depends on surrounding ARM libgcc assembly macro definitions such as `FUNC_START`, register aliases like `xxh`/`xxl`, and lower-level helpers including `__gnu_ldivmod_helper`, `__udivmoddi4`, `__lesf2`, `__ledf2`, `__eqsf2`, and `__eqdf2`. It also depends on EABI attributes being emitted when `__ARM_EABI__` is defined.

## Integration Points
This file is the Thumb-1/Baseline ARM implementation of BPABI entry points that front-end compiler code expects under `__aeabi_*` names. It bridges ARM EABI calling conventions to generic libgcc arithmetic and comparison helpers.

## Risks
The file manually preserves registers to satisfy BPABI status-returning function requirements, so register-save bugs would be ABI-visible. The custom divide-by-zero tail-call setup for v6-m is also fragile because it synthesizes a PC target on the stack rather than using simpler interworking paths.

## Test/Build Signals
Build selection for Thumb-1/v6-m targets is the main structural signal. Validation should include link-level resolution of `__aeabi_*` names, divide-by-zero behavior via `__aeabi_ldiv0`, and comparison semantics for ordinary values, equality, and NaNs.
