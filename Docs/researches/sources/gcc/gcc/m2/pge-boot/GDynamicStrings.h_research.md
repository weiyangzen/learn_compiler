# Research: sources/gcc/gcc/m2/pge-boot/GDynamicStrings.h

## Purpose
`GDynamicStrings.h` is the public C/C++ interface for the generated GNU Modula-2 dynamic string runtime. It exposes the opaque `DynamicStrings_String` handle and declares the full API for constructing, mutating, querying, converting, and debug-tracking dynamic strings.

## Important APIs/Data Structures
- The only public type is `DynamicStrings_String`, declared as an opaque `void *`. Callers cannot see the internal chunk/desriptor layout from this header.
- Construction/destruction APIs: `DynamicStrings_InitString`, `DynamicStrings_InitStringCharStar`, `DynamicStrings_InitStringChar`, `DynamicStrings_KillString`, `DynamicStrings_Fin`.
- Mutation/copy APIs: `DynamicStrings_Mark`, `DynamicStrings_ConCat`, `DynamicStrings_ConCatChar`, `DynamicStrings_Assign`, `DynamicStrings_ReplaceChar`, `DynamicStrings_Dup`, `DynamicStrings_Add`, `DynamicStrings_Mult`, `DynamicStrings_Slice`, `DynamicStrings_RemoveComment`, `DynamicStrings_RemoveWhitePrefix`, `DynamicStrings_RemoveWhitePostfix`, `DynamicStrings_ToUpper`, `DynamicStrings_ToLower`.
- Query/conversion APIs: `DynamicStrings_Length`, `DynamicStrings_Equal`, `DynamicStrings_EqualCharStar`, `DynamicStrings_EqualArray`, `DynamicStrings_Index`, `DynamicStrings_RIndex`, `DynamicStrings_ReverseIndex`, `DynamicStrings_CopyOut`, `DynamicStrings_char`, `DynamicStrings_string`.
- Debug/allocation APIs: `DynamicStrings_InitStringDB`, `DynamicStrings_InitStringCharStarDB`, `DynamicStrings_InitStringCharDB`, `DynamicStrings_MultDB`, `DynamicStrings_DupDB`, `DynamicStrings_SliceDB`, `DynamicStrings_PushAllocation`, `DynamicStrings_PopAllocation`, `DynamicStrings_PopAllocationExemption`.
- The header includes `GSYSTEM.h`, which signals integration with the GNU Modula-2 runtime support layer.

## Control Flow
- At interface level, intended usage is constructor -> optional mutation/query -> conversion/output -> destruction.
- APIs are grouped around two styles:
  - In-place or left-biased operations such as `ConCat`, `ConCatChar`, `Assign`, `ReplaceChar`, `ToUpper`, and `ToLower`.
  - Fresh-result operations such as `Dup`, `Add`, `Mult`, `Slice`, and whitespace/comment trimming helpers.
- Debug entry points parallel the normal constructors/transformers and add source-location metadata for runtime diagnostics.
- Allocation-frame APIs imply scoped control flow for leak checking: callers push a frame before a region, then pop and optionally exempt one survivor string.

## Dependencies
- The header depends only on `<stdbool.h>` and `GSYSTEM.h` from the listed subset.
- ABI decoration is controlled by `_DynamicStrings_C` / `EXTERN`, so the same header supports both declaration and definition contexts.
- `extern "C"` guards indicate the interface is meant to be linked from C++ while preserving C linkage.

## Integration Points
- `GDynamicStrings.cc` is the implementation paired with this header.
- `GFormatStrings.h` includes this header, so formatted string APIs in the same subset build on `DynamicStrings_String`.
- Any module that needs a Modula-2 string abstraction at the C boundary will integrate through this header rather than internal structures.

## Risks
- Opaque-handle design hides ownership rules. Callers must infer from naming that `KillString`/`Fin` release resources and that some mutators may reuse the same underlying object.
- The API mixes returning-new-string semantics and mutate-and-return-self semantics; that contract is not strongly differentiated by type, so misuse is easy at call sites.
- `DynamicStrings_string` returns a raw `void *` C-string pointer, which invites lifetime and aliasing mistakes.
- Search and slice APIs accept signed indices, including negative values, which is powerful but increases edge-case complexity for callers.

## Test/Build Signals
- Header comments reference `DynamicStrings.def`, which signals that this file is generated rather than hand-maintained.
- The presence of debug-specific variants and allocation-frame APIs suggests the runtime is expected to support diagnostic builds or leak checks even when callers only see the public interface.
- Because the interface is pure declarations, verification in this subset depends on successful linkage against `GDynamicStrings.cc` and runtime initialization provided by the module system.
