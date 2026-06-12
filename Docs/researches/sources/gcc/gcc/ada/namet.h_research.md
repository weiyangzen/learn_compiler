# Research: sources/gcc/gcc/ada/namet.h

## Purpose
`namet.h` is the manually maintained C view of GNAT's Ada `Namet` package. It gives C code direct read access to the compiler name table and the shared global name buffer.

## Important APIs/data structures
- `struct Name_Entry` models one name-table slot, including source-character index, length, hash link, flags, and auxiliary integer data.
- `Names_Ptr` and `Name_Chars_Ptr` expose the Ada-managed name-entry and character-storage tables.
- `struct Bounded_String` models the global mutable name buffer.
- Inline helper `Get_Name_String(Name_Id)` returns a NUL-terminated pointer directly into the character table.
- External predicate `Name_Equals(Name_Id, Name_Id)`.

## Control flow
This header mainly exposes data and one inline accessor. `Get_Name_String` computes the table index relative to `First_Name_Id`, then returns the character-table pointer offset by `Name_Chars_Index + 1`, matching GNAT's storage convention.

## Dependencies
- Relies on compiler-wide scalar types such as `Int`, `Short`, `Byte`, `Nat`, `Boolean`, and `Name_Id`, supplied by surrounding GNAT headers.
- Must stay synchronized with Ada units `namet.ads` and `namet.adb`.

## Integration points
- Used by C portions of the compiler back end that need stable access to compiler names without calling back into Ada for every lookup.
- Shares storage allocated and maintained on the Ada side; this header is only a view.

## Risks
- Manual synchronization with the Ada package is the main maintenance hazard; field drift would corrupt cross-language access.
- `Get_Name_String` assumes the underlying table layout and sentinel offset remain unchanged.
- The exposed global buffer is mutable shared state.

## Test/build signals
- Build signal is ABI-compatible compilation against the rest of GNAT headers.
- Strongest behavioral signal is successful compiler/back-end operation that reads names correctly across the Ada/C boundary.
