# Research: sources/cmake/Source/cm_codecvt_Encoding.hxx

## Purpose
Defines the small enumeration that selects how the custom `codecvt` facet should behave.

## Important APIs/Data Structures
- `enum class codecvt_Encoding { None, UTF8, UTF8_WITH_BOM, ANSI, ConsoleOutput };`

## Control Flow
There is no runtime logic here; the enum drives branch selection in `codecvt` construction and conversion behavior.

## Dependencies
- None beyond the language and include guard structure.

## Integration Points
This enum is the shared contract between code deciding desired output encoding and the `codecvt` implementation that performs or skips conversion.

## Risks
The enum includes modes like `UTF8_WITH_BOM`, but the current `codecvt` implementation treats it the same as `UTF8`, so behavior implied by the name may be implemented elsewhere or not at all.

## Test/Build Signals
Validation is indirect through tests of `codecvt` constructor behavior and stream output under each mode.
