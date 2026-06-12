# Research: sources/gcc/libgcc/config/avr/avr-lib.h

## Purpose
This header extends AVR fixed-point support configuration beyond what generic `fixed-bit.h` provides, especially for 8-byte `TA`/`UTA` modes and some float-related compare type setup.

## Important APIs/data structures
- Optional `FLOAT` configuration sets `CMPtype`, `DF`, `DI`, and defines `QItype`.
- Defines AVR-specific fixed-point mode carrier types: `UTAtype` and `TAtype`.
- Supplies mode metadata blocks for `UTA_MODE`, `TA_MODE`, `FROM_UTA`, `TO_UTA`, `FROM_TA`, and `TO_TA`.
- Key metadata macros include `FIXED_SIZE`, `INT_C_TYPE`, `UINT_C_TYPE`, `MODE_NAME`, `MODE_NAME_S`, `MODE_UNSIGNED`, and corresponding `FROM_*`/`TO_*` variants.

## Control flow
- Purely preprocessor-driven: macro blocks activate based on which mode-selection symbols the surrounding generic fixed-point code defines before inclusion.
- The header fills in missing generic definitions so downstream fixed-point templates can instantiate 8-byte signed and unsigned fixed-point routines for AVR.

## Dependencies
- Designed to be included by generic fixed-point runtime code such as `fixed-bit.h`.
- Relies on AVR machine modes and GCC mode attributes (`mode (UTA)`, `mode (TA)`).
- References integer typedefs like `DItype`, `UDItype`, `SItype`, and `USItype` supplied elsewhere in libgcc machinery.

## Integration points
- Bridges AVR target mode peculiarities into generic libgcc fixed-point generation.
- Ensures 8-byte fixed-point modes participate in conversion and operation template instantiation even though generic code does not define them by default.
- The `FLOAT` section helps mixed fixed-point/float code paths use the right compare type mapping.

## Risks
- This file exists because generic infrastructure is not fully mode-generic; careless edits can silently remove TA/UTA support.
- Macro naming must match the expectations of surrounding template code exactly.
- Since behavior is include-context-dependent, include-order or selector-macro mistakes can produce missing functions rather than obvious compile errors.

## Test/build signals
- Comments explicitly document the mismatch with `fixed-bit.h`, which is the main rationale and maintenance clue.
- Presence of both `*_MODE` and `FROM_/TO_` selector blocks shows this header supports both direct mode definitions and conversion template instantiations.
