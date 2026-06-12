# Research: sources/gcc/gcc/xcoff.h

## Purpose

`xcoff.h` is a small compatibility header that centralizes DBX-oriented storage-class constants for the XCOFF object format used on AIX/RS6000 targets.

## Important APIs/Data Structures

- The file exports a set of preprocessor constants rather than functions or types.
- Defined codes include `C_GSYM`, `C_LSYM`, `C_PSYM`, `C_RSYM`, `C_RPSYM`, `C_STSYM`, `C_BCOMM`, `C_ECOML`, `C_ECOMM`, `C_DECL`, `C_ENTRY`, and `C_FUN`.
- The header guard `GCC_XCOFF_H` is the only structural wrapper.

## Control Flow

- There is no runtime control flow in this file.
- Its effect is entirely compile-time: consumers include the header and emit or compare the numeric storage-class values when building XCOFF/DBX metadata.

## Dependencies

- The header is intentionally standalone and does not include other headers.
- Its documented source of truth is IBM AIX XCOFF documentation, specifically the DBX-oriented storage classes.

## Integration Points

- Expected consumers are GCC components that emit, interpret, or label XCOFF debugging/object-file records.
- The constants are target-format specific, so this header participates only when AIX/XCOFF support paths are compiled or maintained.

## Risks

- Because the file is just a table of magic numbers, the main risk is silent drift between GCC and the external XCOFF specification.
- There is no local validation layer, typing, or namespace isolation beyond macros, so collisions or accidental misuse are possible in preprocessor-heavy code.
- Porting or refactoring code around these constants requires preserving the exact numeric values; a wrong constant would likely manifest only in downstream debugger or object-format behavior.

## Test/Build Signals

- Build coverage is minimal but straightforward: successful compilation of XCOFF-related code confirms the header is syntactically available.
- There are no selftests or assertions in this file; behavioral confidence depends on target-specific debug info generation tests elsewhere in GCC's test suite.
