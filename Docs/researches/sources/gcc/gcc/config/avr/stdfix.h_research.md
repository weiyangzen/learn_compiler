# Research: sources/gcc/gcc/config/avr/stdfix.h

## Purpose
`stdfix.h` is the AVR-side implementation of Embedded C fixed-point header support. It maps standard-like fixed-point intrinsic names to AVR builtins, chooses integer carrier typedefs based on AVR `int` size, and optionally layers AVR-LibC additions on top.

## Important APIs/Data Structures
- Integer carrier typedefs such as `int_hr_t`, `uint_uhr_t`, `int_r_t`, `int_lr_t`, `int_k_t`, and larger variants when `__SIZEOF_INT__ == 2`.
- Macro mappings from standard names to AVR builtins:
  - absolute value: `abshr`, `absr`, `abslr`, `abshk`, `absk`, etc.
  - rounding: `roundhr`, `roundr`, `roundhk`, `rounduk`, etc.
  - leading-sign counts: `countlshr`, `countlsr`, `countlshk`, etc.
  - bit reinterpretation in both directions: `bitshr`, `bitsr`, `hrbits`, `rbits`, etc.
  - type-generic helpers: `absfx`, `roundfx`, `countlsfx`.
- Conditional inclusion of `<stdfix-avrlibc.h>`.

## Control Flow
- The header first includes `<stdfix-gcc.h>` and then selects type aliases based on whether AVR uses 16-bit or 8-bit `int`.
- It exposes the fixed-point API as preprocessor aliases to backend builtins instead of inline functions.
- Some wider variants only exist for the 16-bit-`int` configuration, matching the available builtin inventory.
- If AVR-LibC integration is enabled and the supplemental header exists, it is included last.

## Dependencies
- Depends directly on the builtin names declared in [`builtins.def`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/builtins.def).
- Depends on the generic GCC fixed-point support header `<stdfix-gcc.h>`.
- Optionally extends behavior through AVR-LibC's `<stdfix-avrlibc.h>`.

## Integration Points
- This header is the user-facing façade for a large subset of the AVR fixed-point builtins.
- Its conditional typedef layout mirrors AVR ABI variation under `-mint8`, so frontend-visible types stay aligned with backend arithmetic support.
- Comments explicitly connect the semantics to ISO/IEC TR 18037 and note GCC-only extensions.

## Risks
- The macro-only API means correctness depends completely on builtin registration and expansion; there is no fallback implementation here.
- The `__SIZEOF_INT__` split creates two visible APIs: some larger fixed-point helpers disappear on `-mint8`.
- If builtin names or supported type sets drift from [`builtins.def`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/builtins.def), users will get compile failures from this header.

## Test/Build Signals
- Build signal: this header should compile in both normal AVR and `-mint8` modes.
- Strong tests are frontend compile tests that include `<stdfix.h>` and use representative intrinsics in both integer-size configurations.
- AVR-LibC-enabled toolchains should also verify the optional include path and any extra declarations layered from `stdfix-avrlibc.h`.
