# Research: sources/gcc/gcc/m2/pge-boot/GLists.h

## Purpose
`GLists.h` declares the public interface for an unordered list of `unsigned int` values in the generated GNU Modula-2 runtime. It exposes the list as an opaque handle plus a small set of list-manipulation and iteration routines.

## Important APIs/Data Structures
- Public opaque handle type is `Lists_List`, declared as `void *`.
- Lifecycle APIs: `Lists_InitList`, `Lists_KillList`, `Lists_DuplicateList`.
- Element APIs: `Lists_PutItemIntoList`, `Lists_GetItemFromList`, `Lists_GetIndexOfList`, `Lists_NoOfItemsInList`, `Lists_IncludeItemIntoList`, `Lists_RemoveItemFromList`, `Lists_IsItemInList`.
- Iteration API: `Lists_ForeachItemInListDo`, which uses `SymbolKey_PerformOperation`.
- The header includes `GSymbolKey.h`, so callback integration is part of the public contract.

## Control Flow
- Interface-level use is: initialize a list handle -> add/include/remove values -> query membership, position, or count -> optionally iterate with a callback -> destroy or duplicate the list.
- The API uses 1-based indexing semantics for retrieval and index lookup, as implied by the comments and implementation pairing.
- `IncludeItemIntoList` offers a higher-level deduplicating path compared with unconditional `PutItemIntoList`.

## Dependencies
- The header depends on `GSYSTEM.h` and `GSymbolKey.h` plus `<stdbool.h>`.
- Linkage decoration follows the same `_Lists_C` / `EXTERN` generated pattern used across the directory.
- The callback type comes from outside this file, so users of iteration need the `GSymbolKey` callback ABI available.

## Integration Points
- `GLists.cc` is the implementing translation unit.
- Symbol-processing code elsewhere in the compiler/runtime can integrate by storing ids or keys in this list and applying a `SymbolKey_PerformOperation` callback during traversal.
- Because payloads are fixed to `unsigned int`, this header is suitable for integer identifiers rather than general containers.

## Risks
- Opaque-handle design hides whether `NULL` is a valid empty-list state versus an uninitialized handle; callers need the implementation contract to use it safely.
- The API mixes raw insertion and deduplicating insertion, so callers must choose the correct semantic path themselves.
- The callback iterator does not document whether mutation during traversal is safe.
- Like other generated interfaces in this subset, error signaling is minimal and largely implicit.

## Test/Build Signals
- The header banner says it is generated from `Lists.def`, so interface changes are expected to be source-generator driven.
- Successful build verification in this subset requires `GLists.cc` and the `GSymbolKey` declaration chain to be available.
- The small, integer-only API suggests this is infrastructure for generated compiler/runtime support code rather than a user-facing general-purpose collection.
