# Research: sources/gcc/gcc/ada/elists.h

## Purpose
Defines the C view of GNAT element-list storage so tree transformers and GCC-side code can inspect Ada front-end list structures without modifying them.

## Important APIs/Data Structures
- `struct Elist_Header { Elmt_Id first; Elmt_Id last; }`
- `struct Elmt_Item { Node_Id node; Int next; }`
- External storage pointers: `Elists_Ptr`, `Elmts_Ptr`.
- Inline accessors: `Node`, `First_Elmt`, `Last_Elmt`, `Next_Elmt`, `Is_Empty_Elmt_List`.

## Control Flow
- Accessors perform indexed lookup relative to `First_Elist_Id` or `First_Elmt_Id`.
- `Next_Elmt` interprets the `next` field specially: if it falls in `Elist_Range`, the traversal terminates with `No_Elmt`; otherwise the raw next index is returned.
- No mutation paths are provided by design.

## Dependencies
- Relies on Ada-defined scalar types and constants such as `Node_Id`, `Elmt_Id`, `First_Elist_Id`, `First_Elmt_Id`, `No_Elmt`, and `Elist_Range`.
- Uses `INLINE` and `IN(...)` utilities provided by surrounding GNAT headers such as `ada.h`.

## Integration Points
- Acts as the manual C counterpart of `elists.ads`/`elists.adb`.
- Intended for GCC-side tree transformation code that reads GNAT AST list metadata.
- Depends on the caller having initialized global backing arrays from Ada.

## Risks
- Manually synchronized header: comments explicitly warn it must track the Ada package sources.
- Invalid IDs or stale `Elists_Ptr`/`Elmts_Ptr` produce unchecked memory access.
- The sentinel encoding in `next` is non-obvious and easy to misuse outside these helpers.

## Test/Build Signals
- No standalone build rule beyond inclusion in compiler code.
- Useful signals are compile compatibility with the Ada-generated types and integration tests exercising AST traversal from GCC-side consumers.
