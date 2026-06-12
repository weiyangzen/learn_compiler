# Research: sources/gcc/gcc/m2/pge-boot/GDynamicStrings.cc

## Purpose
`GDynamicStrings.cc` implements the generated GNU Modula-2 `DynamicStrings` runtime. It provides a heap-backed string type that supports construction, concatenation, slicing, equality tests, whitespace/comment trimming, case conversion, and conversion back to a cached C `char *`. The implementation is not a flat contiguous string; it stores content in a linked list of fixed-size chunks and layers optional debug/allocation tracking around that representation.

## Important APIs/Data Structures
- Exported string lifecycle and mutation entry points include `DynamicStrings_InitString`, `DynamicStrings_InitStringCharStar`, `DynamicStrings_InitStringChar`, `DynamicStrings_KillString`, `DynamicStrings_Assign`, `DynamicStrings_ConCat`, `DynamicStrings_ConCatChar`, `DynamicStrings_Dup`, `DynamicStrings_Add`, `DynamicStrings_Mult`, `DynamicStrings_Slice`, `DynamicStrings_RemoveComment`, `DynamicStrings_RemoveWhitePrefix`, `DynamicStrings_RemoveWhitePostfix`, `DynamicStrings_ToUpper`, and `DynamicStrings_ToLower`.
- Exported read/query helpers include `DynamicStrings_Length`, `DynamicStrings_Equal`, `DynamicStrings_EqualCharStar`, `DynamicStrings_EqualArray`, `DynamicStrings_Index`, `DynamicStrings_RIndex`, `DynamicStrings_ReverseIndex`, `DynamicStrings_CopyOut`, `DynamicStrings_char`, and `DynamicStrings_string`.
- Debug/allocation tracking entry points include `DynamicStrings_InitStringDB`, `DynamicStrings_InitStringCharStarDB`, `DynamicStrings_InitStringCharDB`, `DynamicStrings_MultDB`, `DynamicStrings_DupDB`, `DynamicStrings_SliceDB`, `DynamicStrings_PushAllocation`, `DynamicStrings_PopAllocation`, and `DynamicStrings_PopAllocationExemption`.
- Core private structures:
  - `DynamicStrings_Contents` stores one chunk of up to `MaxBuf` characters plus its `len` and `next` pointer.
  - `DynamicStrings_descriptor` stores cached `char *` state (`charStar`, size, valid flag), allocation/debug state, and a `garbage` chain.
  - `DynamicStrings_stringRecord` combines contents, descriptor head, and debug metadata.
  - `DynamicStrings_frameRec` tracks per-scope allocated/deallocated strings when allocation checking is enabled.
- Global state is process-wide: `Initialized`, `frameHead`, and `captured`.

## Control Flow
- Module initialization enters through `_M2_DynamicStrings_init`, which clears `Initialized` and calls `Init`. `Init` performs one-time setup and pushes an allocation frame.
- Constructors allocate a `DynamicStrings_stringRecord`, initialize the first chunk, allocate the descriptor, and register debug info. `InitString` copies array input first; `InitStringCharStar` reads from a C string; `InitStringChar` delegates through `InitString`.
- Most mutators operate in-place on the existing chunk chain. `ConCat` appends the right operand chunk-by-chunk into the left operand and records garbage relationships so aliased operands are not immediately lost. `ConCatChar` appends one character into the tail chunk, extending the chain if needed.
- Copy-style helpers build on the mutators. `Dup` creates an empty string then `Assign`s from the source. `Add` duplicates into a fresh empty string and concatenates both operands. `Mult` is recursive and repeatedly concatenates the same source.
- Slice/search helpers walk the linked chunk list using global offsets. `Slice` normalizes negative bounds, allocates a fresh destination, and copies only overlapping chunk ranges. `Index`, `RIndex`, and `ReverseIndex` map logical string positions back onto chunk-local offsets.
- `DynamicStrings_string` materializes a contiguous cached `char *` only when the cache is invalid. It reallocates the cache if needed, copies the chunk chain into the cache, nul-terminates it, and sets `charStarValid`.
- `KillString` recursively frees the garbage chain, cached `char *`, descriptor, and linked chunks. When `PoisonOn` is disabled, storage is actually deallocated; when enabled, the descriptor state is marked poisoned for debugging.
- Allocation checking is scoped with `PushAllocation`/`PopAllocation*`. `PopAllocationExemption` traverses the tracked allocation list, prints leaked-string diagnostics, and can terminate if `halt` is true.

## Dependencies
- Direct includes are `GDynamicStrings.h`, `Glibc.h`, `GStrLib.h`, `GStorage.h`, `GAssertion.h`, `GSYSTEM.h`, `GASCII.h`, and `GM2RTS.h`.
- Storage comes from `Storage_ALLOCATE`, `Storage_DEALLOCATE`, and related runtime allocators.
- String length and copying depend on `StrLib_StrLen`, `memcpy`, `libc_strlen`, and `libc_memset`.
- Error handling and termination depend on `Assertion_Assert`, `M2RTS_HALT`, `M2RTS_Halt`, and `libc_exit`.
- ASCII constants such as `ASCII_nul`, `ASCII_nl`, and `ASCII_tab` define parsing and termination behavior.

## Integration Points
- `GDynamicStrings.h` is the public contract for all exported functions in this implementation.
- `GFormatStrings.h` depends on `DynamicStrings_String`, so this module is the string substrate for formatting APIs in the same subset.
- The code is generated from `DynamicStrings.mod`, and the exported `_M2_DynamicStrings_init` / `_M2_DynamicStrings_fini` hooks indicate that the Modula-2 runtime expects module-level initialization and finalization symbols.
- Consumers that need a C string are expected to call `DynamicStrings_string`; the cache invalidation logic means in-place mutators must run before any C-string consumers read the result.

## Risks
- Several operations are recursive over linked chunks or repetition counts, especially `KillString`, `Length`, and `Mult`; deep strings or large multipliers can amplify stack use and runtime cost.
- `ConCat` mutates the left operand instead of always returning a new value. Callers that assume persistent/immutable semantics can accidentally observe aliasing or invalidated cached `char *` data.
- `DynamicStrings_string` exposes an internal cached pointer owned by the descriptor. Any later mutator invalidates that cache, so external code must not treat the returned pointer as stable across mutations or destruction.
- `RIndex` assigns `j = k` when a match is found while `k` is incremented separately; that is an unusual implementation detail worth rechecking if callers depend on exact last-match offsets.
- Allocation/debug protections are largely compiled out because `PoisonOn`, `DebugOn`, `CheckOn`, and `TraceOn` are constant `false` in this generated file. Production behavior therefore lacks most self-checking paths.
- `DynamicStrings_char` returns `ASCII_nul` on out-of-range access, which can hide indexing mistakes instead of surfacing them.

## Test/Build Signals
- The file banner says it is auto-generated by `mc` from `DynamicStrings`, so manual edits are expected to be overwritten by regeneration.
- Exported `_M2_DynamicStrings_init` and `_M2_DynamicStrings_fini` functions are strong build/runtime signals that this object participates in the GNU Modula-2 module initialization scheme.
- The implementation includes many internal debug helpers (`DumpString`, `DumpState`, allocation frames), which signals that leak/invariant testing existed in the source design even though the constant feature flags disable most of it in this generated artifact.
