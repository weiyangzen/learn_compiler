# Research: sources/gcc/gcc/ada/gcc-interface/cuintp.cc

## Purpose
Implements the C++ side of GNAT universal-integer conversion for the GCC interface. It translates between GNAT’s table-backed `Uint` representation and GCC constant trees used during code generation.

## Important APIs/Data Structures
- `tree UI_To_gnu(Uint Input, tree type)`: converts a GNAT universal integer to a GCC `INTEGER_CST` or `REAL_CST`.
- `Uint UI_From_gnu(tree Input)`: converts a GCC integer constant back into GNAT `Uint`.
- Helper `build_cst_from_int(tree type, HOST_WIDE_INT low)`.
- Depends on `Uints_Ptr`, `Udigits_Ptr`, `Uint_Direct_Last`, `Uint_Direct_Bias`, `Base`, `UI_Base`, `Vector_Template`, and `Int_Vector`.

## Control Flow
- `UI_To_gnu` chooses a computation type, handling biased integer types specially by switching to the base type first.
- Small direct `Uint` values are decoded arithmetically; larger ones are reconstructed digit by digit from GNAT’s digit tables.
- When no target type is supplied, the function widens unsigned integer types as needed to avoid overflow and returns `NULL_TREE` if no wider mode exists.
- `UI_From_gnu` fast-paths values fitting signed 32-bit via `UI_From_Int`; larger signed-64-bit values are decomposed by repeated mod/divide against `UI_Base` and interned via `Vector_To_Uint`.

## Dependencies
- GCC tree, folding, mode, and layout headers.
- GNAT headers `ada.h`, `types.h`, `uintp.h`, `sinfo.h`, `ada-tree.h`, `gigi.h`.

## Integration Points
- Part of the GCC-interface translation layer where Ada compile-time integers become GCC constants and vice versa.
- Relies on `ada-tree.h` semantics like `TYPE_BIASED_REPRESENTATION_P` and `get_base_type`.

## Risks
- Wrong overflow handling or type widening here can directly cause wrong constant folding.
- The implementation assumes `HOST_BITS_PER_WIDE_INT >= 64`.
- Conversion between Ada’s digit-table encoding and GCC trees is subtle for biased or floating-point target types.

## Test/Build Signals
- Compiles as a GCC-interface C++ source and is exercised broadly by constant folding during Ada compilation.
- Strong tests are Ada constant-expression regressions covering large integers, negative values, biased representations, and conversions into floating-point types.
