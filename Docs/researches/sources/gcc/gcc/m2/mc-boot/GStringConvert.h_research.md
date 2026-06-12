# Research: sources/gcc/gcc/m2/mc-boot/GStringConvert.h

## Purpose
This header exposes the public C ABI for the Modula-2 `StringConvert` runtime unit. It declares conversion routines between `DynamicStrings_String` and integer, cardinal, and floating-point types, along with decimal formatting helpers.

## Important APIs/Data Structures
The core type is `DynamicStrings_String` from `GDynamicStrings.h`. The API groups naturally into formatting functions such as `StringConvert_IntegerToString`, `StringConvert_CardinalToString`, `StringConvert_LongrealToString`, parsing functions such as `StringConvert_StringToInteger`, `StringConvert_StringToLongreal`, and convenience wrappers such as `StringConvert_stoi`, `itos`, `ctos`, `hstoi`, `bstoc`, `stor`, and `stolr`. `bool *found` output parameters are used on parser entry points to report whether any legal numeric token was seen.

## Control Flow
The header itself contains no executable logic. Its control-flow significance is in how it partitions callers toward either generic base-aware conversions or fixed-base wrappers, and in how `_StringConvert_C` toggles `EXTERN` between definition and declaration mode.

## Dependencies
`config.h`, `system.h`, `<stdbool.h>`, and `GDynamicStrings.h` are required. The local `PROC` typedef pattern matches the rest of the generated runtime headers even though this unit does not export procedure-valued parameters.

## Integration Points
Any C or C++ code embedding the GNU Modula-2 runtime can call these symbols directly because the declarations are wrapped in `extern "C"`. The header is the contract consumed by `GStringConvert.cc` and by other runtime units that need string/numeric conversion without knowing the Modula-2 source.

## Risks
The header reflects a large API surface with many near-duplicate entry points, which increases the chance that callers choose a wrapper with weaker error signaling than the base-aware parser that also exposes `found`. Because ownership rules for `DynamicStrings_String` are not described here, callers must already understand the `GDynamicStrings` lifecycle conventions. The header also cannot signal implementation caveats such as saturation, rounding behavior, or generator defects.

## Test/Build Signals
The auto-generated banner shows the header is derived from `StringConvert.def`, so edits belong in the source definition rather than here. Conventional include guards, `extern "C"` wrapping, and the `EXTERN` macro pattern indicate this header is meant to compile cleanly in both C and C++ runtime builds. There are no inline checks or test scaffolds in the declaration file itself.
