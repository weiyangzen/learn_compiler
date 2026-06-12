# Research: sources/gcc/gcc/lto/common.cc

## Purpose
`common.cc` is a tiny shared-definition unit for string tables used by both the linker plugin side and `lto1`. It centralizes textual names for LTO symbol kind, visibility, and resolution enums so other components can print stable diagnostics or dumps without duplicating the tables.

## Important APIs/data structures
- `lto_kind_str[5]` maps symbol kinds such as `DEF`, `WEAKDEF`, `UNDEF`, and `COMMON`.
- `lto_visibility_str[4]` maps symbol visibilities such as `DEFAULT`, `PROTECTED`, `INTERNAL`, and `HIDDEN`.
- `lto_resolution_str[10]` maps plugin resolution states including `PREVAILING_DEF`, `PREEMPTED_IR`, and `PREVAILING_DEF_IRONLY_EXP`.
- All three arrays are declared with hidden visibility so they can be shared inside the toolchain without becoming broad exported ABI.

## Control flow
There is no executable control flow in this file. The unit is loaded so the linker or LTO tool has one canonical storage location for these constant string arrays.

## Dependencies
- The file includes only `common.h`, so its direct dependency surface is intentionally minimal.
- The contents conceptually depend on enum layouts defined elsewhere in the GCC/LTO/plugin interfaces; the arrays must stay index-aligned with those enum values.

## Integration points
- Dumping, diagnostics, or plugin-reporting code can index these arrays when converting internal enum values into human-readable text.
- Because `lto_resolution_str` is also present as a private static table in the header-side stub used by some consumers, consistency between this translation unit and header declarations matters.

## Risks
- The main risk is index drift: if the underlying enums gain, remove, or reorder values without updating these arrays, downstream printing becomes misleading or out of bounds.
- Hidden visibility reduces ABI surface, but it also means consumers must link the intended object rather than expecting public symbol export.

## Test/build signals
- This file is so small that its main build signal is successful linkage against users of the arrays.
- Runtime validation is indirect: correct dump/diagnostic text for symbol kind, visibility, and resolution values is the observable signal that the tables still match their enums.
