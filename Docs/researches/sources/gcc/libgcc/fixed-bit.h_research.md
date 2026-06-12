# Research: sources/gcc/libgcc/fixed-bit.h

## Purpose
`fixed-bit.h` is the macro metaprogramming layer that describes every supported fixed-point mode and conversion combination for `fixed-bit.c`. It maps GCC machine modes onto C typedefs, bit widths, helper symbol names, and conversion metadata.

## Important APIs/data structures
- Defines mode typedefs such as `QQtype`, `HQtype`, `SQtype`, `DQtype`, `TQtype`, `HAtype`, `SAtype`, `DAtype`, and unsigned variants, plus integer and float typedefs.
- Builds per-mode macros like `FIXED_SIZE`, `INT_C_TYPE`, `UINT_C_TYPE`, `DINT_C_TYPE`, `MODE_NAME`, `MODE_UNSIGNED`, `FBITS`, `IBITS`, `I_F_BITS`, `PADDING_BITS`, and `HAVE_PADDING_BITS`.
- Defines symbol constructors such as `FIXED_ADD`, `FIXED_DIVHELPER`, `FIXED_SSADD`, `FIXED_USDIV`, `FIXED_CMP`, and conversion names based on `FROM_*`/`TO_*`.
- `INTunion` is the key helper union for half-word decomposition when no full double-width arithmetic type exists.

## Control flow
- There is no runtime logic; everything is decided during preprocessing.
- The header first declares available scalar/mode typedefs depending on target word size and long-long availability.
- It then selects one active fixed-point mode or one source/destination conversion pair and derives all widths, symbol names, and helper prototypes from that selection.
- Later sections classify conversion source/target types as signed integer, unsigned integer, floating-point, or fixed-point and compute the bit-width relationships that `fixed-bit.c` consumes.

## Dependencies
- Depends on GCC target macros such as `MIN_UNITS_PER_WORD`, `LONG_LONG_TYPE_SIZE`, `__QQ_FBIT__`, `__QQ_IBIT__`, and similar per-mode constants.
- Optionally depends on `LIBGCC2_GNU_PREFIX` to alter exported helper names.
- Uses compiler mode attributes heavily; this header is meaningful only inside GCC/libgcc builds.

## Integration points
- It is the sole configuration interface for `fixed-bit.c`.
- `fixed-obj.mk` and `gen-fixed.sh` generate the compile-time `-D` flags that choose which part of this header becomes active for a given object.
- The symbol naming macros ensure the resulting objects match GCC’s expected libgcc ABI names.

## Risks
- This file is dense and macro-heavy; small mistakes propagate into many generated objects.
- Availability of wider intermediate types changes both algorithm choice and helper prototypes, so unusual targets need careful configuration.
- Conversion sections encode many ABI assumptions about mode availability and bit counts; unsupported targets may fail in non-obvious ways if macros are only partially defined.

## Test/build signals
- Most failures show up during compilation as undefined macros, missing typedefs, or incompatible prototypes.
- Good validation includes ensuring every generated object exports the expected symbol name and mode-specific arithmetic behaves consistently across signed/unsigned families.
- Targets with reduced word sizes are particularly valuable for coverage because they stress the fallback half-word paths.
