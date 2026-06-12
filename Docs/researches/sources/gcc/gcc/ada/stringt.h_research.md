# Research: sources/gcc/gcc/ada/stringt.h

## Purpose
This header exposes read-only accessors for GNAT's compiler string table so C-side tree transformers can inspect stored string literals without mutating Ada-owned tables.

## Important APIs/data structures
- `struct String_Entry` stores `String_Index` and `Length`.
- Global pointers `Strings_Ptr` and `String_Chars_Ptr` point at the Ada-managed metadata table and character storage.
- Inline accessors `String_Length` and `Get_String_Char` map a `String_Id` plus index into those tables.

## Control flow
- `String_Length` subtracts `First_String_Id` to index the metadata table and returns the recorded length.
- `Get_String_Char` performs the same base-index normalization, then resolves the requested code point in `String_Chars_Ptr`.
- There is no mutation path in this header by design.

## Dependencies
- Relies on type definitions such as `Int`, `Char_Code`, and `String_Id` from surrounding Ada compiler headers.
- Assumes global pointers are initialized by Ada code before any inline accessor runs.

## Integration points
- Used by GNAT tree transformation code that needs stable access to compiler-maintained string constants.
- Closely coupled to the Ada `Stringt` package and must stay synchronized with `stringt.ads`/`stringt.adb`.

## Risks
- The API is unchecked: invalid `String_Id` or `Index` values become raw memory reads.
- Because the header is maintained manually, divergence from the Ada package is an ABI/semantic risk.
- Global pointer setup is external, so misuse before initialization would crash or corrupt analysis.

## Test/build signals
- Header-only; validation comes from successful compilation of consumers and correct behavior of tree transformation passes.
- The comments explicitly document synchronization requirements with the Ada sources, which is a maintenance signal rather than an enforced test.
