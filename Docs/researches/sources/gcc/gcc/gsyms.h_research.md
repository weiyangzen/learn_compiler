# Research: sources/gcc/gcc/gsyms.h

## Purpose
This header defines symbolic constants for SDB/COFF-style debug symbol encoding used by GCC. It provides enums for storage classes, base types, derived type classes, and bit masks/shifts used to encode or decode debugger symbol information.

## Important APIs/Data Structures
- `enum sdb_storage_class`: values such as `C_AUTO`, `C_EXT`, `C_LABEL`, `C_FCN`, `C_FILE`, `C_HIDDEN`.
- `enum sdb_type`: primitive/base type codes such as `T_CHAR`, `T_INT`, `T_STRUCT`, `T_ENUM`, and unsigned variants.
- `enum sdb_type_class`: derived type classes `DT_NON`, `DT_PTR`, `DT_FCN`, `DT_ARY`.
- `enum sdb_masks`: bit masks and shifts including `N_BTMASK`, `N_TMASK`, `N_BTSHFT`, `N_TSHIFT`.
- Macro marker `__GNU_SYMS__`.

## Control Flow
This header is purely declarative. Runtime users include it to name magic numbers when constructing or decoding debug records; the actual control flow lives in whichever GCC debug-output modules consume these constants.

## Dependencies
- Minimal direct dependencies; it is a standalone header guarded by `GCC_GSYMS_H`.
- Semantically tied to COFF/SDB debug record formats and any GCC back ends or debug emitters that still target those encodings.

## Integration Points
- Used wherever GCC needs portable symbolic names for classic SDB/COFF debug metadata instead of raw integers.
- The split between base types, derived type classes, and masks implies integration with bitfield packing/unpacking logic in debug-info emission code.

## Risks
- These values are ABI/protocol-facing. Any accidental change would break compatibility with consumers expecting historical SDB/COFF encodings.
- The header is stable but niche; low-touch code like this can be easy to overlook when modernizing adjacent debug infrastructure.

## Test/Build Signals
- No local tests in the file.
- The strongest signal is long-term stability: this is protocol constant data, so breakage would usually appear in target-specific debug output validation rather than unit tests.
