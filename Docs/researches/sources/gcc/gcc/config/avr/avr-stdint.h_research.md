# Research: sources/gcc/gcc/config/avr/avr-stdint.h

## Purpose
This file defines the AVR target's `<stdint.h>` type-name macros for configurations using newlib, with special attention to `-mint8`. Its job is to tell GCC's stdint-generation machinery which C type spellings should back the fixed-width, least-width, fast-width, atomic, and pointer-sized integer typedefs on AVR.

## Important APIs/Data Structures
- The file is entirely macro-driven. Key definitions include:
  - `SIG_ATOMIC_TYPE`
  - `INT8_TYPE`, `INT16_TYPE`, `INT32_TYPE`, `INT64_TYPE`
  - `UINT8_TYPE`, `UINT16_TYPE`, `UINT32_TYPE`, `UINT64_TYPE`
  - `INT_LEAST*` and `UINT_LEAST*`
  - `INT_FAST*` and `UINT_FAST*`
  - `INTPTR_TYPE` and `UINTPTR_TYPE`
- The macros are parameterized by target-wide configuration macros:
  - `INT_TYPE_SIZE`
  - `PTRDIFF_TYPE`
  - `SIZE_TYPE`
  - optional predefinition of `UINTPTR_TYPE`
- The values are string literals naming C types, which is the convention GCC uses when synthesizing target stdint headers.

## Control Flow
- There is no runtime control flow. Selection happens entirely in the preprocessor through ternary macro expressions.
- The central branch point is `INT_TYPE_SIZE == 16`:
  - On conventional AVR where `int` is 16 bits, `int16_t` maps to `int`, `int32_t` maps to `long int`, and 64-bit types map to `long long`.
  - Under `-mint8`, where `int` becomes 8 bits, the file shifts 16-bit definitions to `long int`, 32-bit definitions to `long long int`, and disables 64-bit fixed-width support by defining the corresponding macro as `0`.
- The same `INT_TYPE_SIZE` split determines the `fast` 16-bit types. The file intentionally keeps `INT_FAST8_TYPE` and `UINT_FAST8_TYPE` at 8-bit width rather than widening them.

## Dependencies
- The header depends on GCC's target stdint-generation framework understanding these specific macro names and string-valued type designators.
- It assumes a newlib-based environment, as stated in the file header comment.
- The `-mint8` option is a core dependency for the nonstandard branch: the entire file exists to preserve sensible stdint typedefs when AVR `int` is only 8 bits.

## Integration Points
- GCC's internal stdint header generation reads these macros when building the target-facing `<stdint.h>` definitions for AVR/newlib toolchains.
- The file complements, rather than replaces, generic GCC/newlib stdint logic. Its comments explicitly say the intent is to match `newlib-stdint.h` except for AVR-specific atomicity and fast-8-bit choices.
- `INTPTR_TYPE` and `UINTPTR_TYPE` connect this target-specific file to the wider GCC type system by reusing `PTRDIFF_TYPE` and `SIZE_TYPE`.

## Risks
- The main risk is ABI/type-definition mismatch. If these macro spellings diverge from the actual AVR ABI or from newlib expectations, user-visible typedefs in `<stdint.h>` become wrong.
- Returning `0` for 64-bit type macros when `INT_TYPE_SIZE != 16` is deliberate but fragile: any consumer that assumes 64-bit fixed-width types always exist would break.
- The file encodes AVR-specific atomicity assumptions by setting `SIG_ATOMIC_TYPE` to `char`. If future hardware or runtime guarantees change, this choice may need revision.
- Because the file is pure macro configuration, errors are easy to overlook until generated headers or user code expose them.

## Test/Build Signals
- The strongest signal is in the comments: the file is intended to produce the same results as `newlib-stdint.h` except for explicitly documented AVR differences.
- Build validation is indirect: successful generation of target `<stdint.h>` and correct typedef expansion in AVR toolchains.
- Practical regression checks would be compile-time assertions in generated headers or tests that confirm widths and signedness under both normal AVR mode and `-mint8`.
- No executable tests live here. The file's correctness is measured by generated header contents and ABI-consistent behavior in downstream C/C++ code.
