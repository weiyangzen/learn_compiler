# Research: sources/gcc/gcc/ada/uintp.h

## Purpose
This header exposes GNAT universal-integer services to C/C++ code. It lets compiler-side helpers inspect, compare, and convert Ada multi-precision integer values represented indirectly through `Uint`.

## Important APIs/data structures
- `struct Uint_Entry` stores length and digit-table location for multi-precision values.
- Conversion/comparison APIs include `UI_Is_In_Int_Range`, `UI_To_CC`, `UI_From_CC`, `UI_To_Int`, `UI_From_Int`, `UI_To_gnu`, `UI_From_gnu`, `UI_Eq`, and `UI_Lt`.
- `Vector_To_Uint` converts an Ada-style aligned fat pointer `Int_Vector` into a `Uint`.
- Global tables `Uints_Ptr` and `Udigits_Ptr` expose the backing representation, while `UI_Base` and `UI_No_Uint` define representation constants.

## Control flow
- This file contains declarations only; runtime control flow lives in the Ada/C implementations behind these exported symbols.
- The documented representation model is split: small values may be encoded directly in `Uint`, larger values index into `Uints_Ptr`/`Udigits_Ptr`.

## Dependencies
- Depends on GNAT core types like `Uint`, `Boolean`, `Char_Code`, and GCC `tree`.
- Uses `extern "C"` to stabilize linkage for C++ consumers.

## Integration points
- Used by GCC-facing Ada compiler code that must convert between Ada universal integers and GCC trees or plain host integers.
- Closely tied to Ada package `Uintp` and its backing tables.

## Risks
- The direct-vs-indirect representation split is only documented here; callers that assume table-backed storage for every value would be wrong.
- ABI mismatches in fat-pointer layout or table ownership would break numeric decoding in subtle ways.
- Manual synchronization with `uintp.ads` is required.

## Test/build signals
- Header-only interface; validation comes from successful Ada frontend and GCC tree-conversion builds.
- The presence of GCC-tree conversion APIs is a signal that integration failures would often surface during middle-end interaction rather than isolated unit tests.
