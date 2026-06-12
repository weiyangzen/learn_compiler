# Research: sources/gcc/gcc/config/nds32/nds32_intrinsic.h

## Purpose
This header is the public intrinsic surface for the GCC NDS32 target. It defines vector typedefs, register/cache-control/interrupt constants, compatibility aliases, and a very large macro layer that maps user-facing `__nds32__*` names to GCC `__builtin_nds32_*` builtins.

## Important APIs/data structures
- Vector typedefs: `int8x4_t`, `int16x2_t`, `int32x2_t`, `uint8x4_t`, `uint16x2_t`, `uint32x2_t`.
- Enumerations for architectural selectors: `nds32_intrinsic_registers`, `nds32_cctl_valck`, `nds32_cctl_idxwbinv`, `nds32_cctl_vawbinv`, `nds32_cctl_idxread`, `nds32_cctl_idxwrite`, `nds32_dpref`.
- Interrupt and exception numeric macros such as `NDS32_INT_H0` through `NDS32_INT_DSSIM`.
- Compatibility aliases such as `NDS32_SR_*`, `NDS32_USR_*`, `NDS32_CCTL_*`, `NDS32_DPREF_*`.
- Builtin wrapper macros covering register access, memory barriers, cache/TLB operations, interrupt control, DSP/SIMD arithmetic, floating-point control, unaligned access, and ABI helpers like `__nds32__return_address`.

## Control flow
This file is declarative. Runtime behavior is delegated entirely through macro expansion into GCC builtins. The only effective “flow” is name translation: user code includes the header, uses wrapper macros, and GCC lowers those builtins during compilation.

## Dependencies
- Relies on GCC support for `__attribute__((vector_size(...)))`.
- Relies on many target-specific builtins named `__builtin_nds32_*`.
- Uses target configuration macros such as `__NDS32_EB__`.

## Integration points
- Included by NDS32 user code or runtime code that wants stable intrinsic names instead of raw builtins.
- Couples user source to the NDS32 backend’s builtin table; any backend rename or removal breaks the wrapper layer.
- Provides compatibility aliases so older code can use macro names instead of enum constants directly.

## Risks
- The file is ABI- and codegen-sensitive: wrong register IDs or builtin mappings would silently target the wrong architectural feature.
- The macro surface is extremely broad, so backend drift can leave wrappers stale.
- Vector typedefs and endian-sensitive behavior depend on target configuration macros being accurate.
- There is little type safety because most entry points are preprocessor macros over builtins.

## Test/build signals
- Include guard `_NDS32_INTRINSIC_H`.
- Successful builds require the NDS32 backend to define all referenced builtins.
- Coverage should come from backend builtin tests, assembler output checks, and compile-only tests for representative wrappers and enum constants.

