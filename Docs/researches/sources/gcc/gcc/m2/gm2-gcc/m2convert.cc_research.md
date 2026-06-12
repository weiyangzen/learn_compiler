# Research: sources/gcc/gcc/m2/gm2-gcc/m2convert.cc

## Purpose
`m2convert.cc` centralizes Modula-2 value conversion into GCC `tree` nodes. It handles plain `VAL`-style conversions, string and character to array conversions, implicit-conversion warnings, and special handling for GNU Modula-2 generic SYSTEM types such as BYTE, LOC, and word-sized ISO aggregates.

## Important APIs/data structures
- `m2convert_BuildConvert(location, type, value, checkOverflow)` is the main entry point. It folds the source expression, normalizes function designators to addresses, detects string/character special cases, recognizes ISO generic storage types, and either calls `convert_and_check` or raw `convert_loc`.
- `m2convert_ConvertConstantAndCheck` is the constant-only path used when front-end semantics require overflow-checked constant conversion.
- `m2convert_ConvertString`, `convert_char_to_array`, and `convert_string_to_array` build fixed-size character array constructors.
- `converting_ISO_generic`, `const_to_ISO_type`, and `const_to_ISO_aggregate_type` reinterpret or serialize generic system values into `ARRAY OF LOC` layouts, including endianness-sensitive byte ordering via `BYTES_BIG_ENDIAN`.
- Warning helpers are trimmed from GCC C front-end logic: `unsafe_conversion_p`, `conversion_warning`, `warnings_for_convert_and_check`, and `convert_and_check`.

## Control flow
- `m2convert_BuildConvert` first strips nops and folds constants, then:
  1. Converts one-character string constants to ordinal values when the destination is ordinal.
  2. Converts `FUNCTION_DECL` values into addresses if needed.
  3. Tries ISO generic reinterpretation for BYTE/LOC/WORD families.
  4. Handles destination `ARRAY OF CHAR` by expanding a character or string into an array constructor with padding.
  5. Falls back to GCC conversion, optionally with warning/overflow checks.
- Constant conversion to ISO aggregate types serializes the integer into bytes by repeated `mod 256` and `div 256`, then reverses constructor elements on big-endian targets so the logical array order stays correct.
- `m2convert_GenericToType` is intentionally narrow: it only converts generic word-family constants and otherwise leaves the expression untouched.

## Dependencies
- GCC internals from `gcc-consolidation.h`, especially `tree`, folding, `convert_loc`, `warning_at`, and integer/real constant helpers.
- Front-end helper modules:
  - `m2decl` for integer and string constants.
  - `m2expr` for folding, comparisons, arithmetic, and size calculations.
  - `m2type` for Modula-2 canonical types and array-constructor helpers.
  - `m2tree` for skipping type declarations and ordinal checks.
  - `m2statement` and `m2treelib` are included but only lightly involved here.

## Integration points
- Used by expression-building code to implement implicit and explicit conversions consistently with Modula-2 semantics.
- Tied closely to SYSTEM type definitions from `m2type`; changing BYTE/LOC/WORD representations changes the behavior here.
- Emits GCC diagnostics directly, so it is part of the front-end’s warning surface for `-Wconversion`, `-Wsign-conversion`, `-Wfloat-conversion`, and overflow-related diagnostics.

## Risks
- Generic reinterpretation depends on exact size equality and address-based punning; representation changes or stricter aliasing assumptions could break semantics.
- `const_to_ISO_aggregate_type` manually reconstructs byte arrays and is sensitive to endianness and signed-value normalization.
- The file includes `m2expr.h` twice, harmless but sloppy.
- `m2convert_convertToPtr` checks `TREE_CODE(TREE_TYPE(type)) == POINTER_TYPE`; the parameter name suggests an expression, but the implementation relies on `TREE_TYPE` directly and could be misread by callers.

## Test/build signals
- No file-local tests are present.
- Build-time signals are strong: this unit uses generated GCC tree constructors, target macros such as `BYTES_BIG_ENDIAN`, and warning option enums, so it is compiled as part of the GCC gm2 front end rather than as a standalone library.
- Behavior worth regression coverage includes implicit conversion warnings, `ARRAY OF CHAR` padding, and ISO generic constant layout on both little- and big-endian targets.
