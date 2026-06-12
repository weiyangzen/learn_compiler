# Research: sources/gcc/libgcc/libgcc2.h

## Purpose
Defines the mode-specific types, naming macros, ABI aliases, tables, and external prototypes used by `libgcc2.c` and the rest of `libgcc`'s arithmetic helper layer. It is the contract that turns target word-size configuration into concrete runtime helper names and types.

## Important APIs/data structures
- Mode-based typedefs: `QItype`, `HItype`, `SItype`, `DItype`, `TItype`, floating types `SFtype`/`DFtype`/`XFtype`/`TFtype`, and complex variants.
- Word-family aliases: `Wtype`, `UWtype`, `DWtype`, `UDWtype`, `cmp_return_type`, `shift_count_type`.
- Symbol-name composition macros `__N`, `__NW`, `__NDW` that map helper names to ABI spellings.
- `DWstruct` and `DWunion` for splitting/joining double-word integers.
- External tables `__popcount_tab` and `__clz_tab`.
- Prototypes for arithmetic, conversion, complex, trampoline, stack-exec, and `_BitInt` helpers.

## Control flow
This is a preprocessor-heavy header. It first exposes common runtime entry points, then derives which scalar and floating modes exist, prohibits accidental use of builtin C type names in the mode-sensitive part of `libgcc2.c`, and selects the word model from `LIBGCC2_UNITS_PER_WORD`. The rest of the file computes helper names and prototypes from that word model and feature macros.

## Dependencies
- Requires target configuration macros such as `MIN_UNITS_PER_WORD`, `__LIBGCC_HAS_*_MODE__`, `__libgcc_cmp_return__`, `__libgcc_shift_count__`, endian macros, and optional `_BitInt` macros.
- Includes `longlong.h` near the end for low-level arithmetic primitives.

## Integration points
- Included directly by `libgcc2.c`.
- Provides exported prototypes that other runtime pieces and targets can reference.
- Makes symbol naming consistent across different word sizes and `__gnu_` prefix policies.

## Risks
- Incorrect target macro definitions here ripple into symbol ABI mismatches or broken helper semantics.
- The temporary poisoning of builtin type names is intentional but brittle if future edits place ordinary declarations in the wrong region.
- `_BitInt` support adds another dimension of target-specific configuration.

## Test/build signals
- Build-time signal is successful preprocessing/compilation across multiple target configurations and word sizes.
- Link-time signal is consistent symbol naming between compiler-emitted calls and generated `libgcc` objects.
