# Chunk Research: chunk_0c39a3ff04af_0002

Source path: `sources/llvm-project/lldb/source/Target/Process.cpp`
Line range: 7081-7226

## Scope

This chunk closes the helper sequence for LLDB process core-file memory range selection, then defines two `Process` member helpers:

- `Process::CalculateCoreFileSaveRanges(const SaveCoreOptions &, CoreFileMemoryRanges &)`
- `Process::CalculateCoreFileThreadList(const SaveCoreOptions &)`
- `Process::SetAddressableBitMasks(AddressableBits)`

The visible logic is part of the `Process::SaveCore(...)` support path declared in `lldb/Target/Process.h`, but this chunk does not perform core-file writing itself.

## APIs And Responsibilities

`GetCoreFileSaveRangesStackOnly(Process &, const MemoryRegionInfos &, CoreFileMemoryRanges &, std::set<addr_t> &)`: static file-local helper that appends stack memory regions not already represented by stack-pointer-derived ranges. It checks each `MemoryRegionInfo` for `IsStackMemory() == eLazyBoolYes` and skips regions whose end address is already present in `stack_ends`. It calls the cross-chunk `AddRegion` helper with `try_dirty_pages = true`, so stack-only style prefers dirty-page subranges when region metadata supports them.

`Intersect(const MemoryRegionInfo &, const MemoryRegionInfo::RangeType &)`: static file-local helper that creates a new `MemoryRegionInfo` preserving LLDB permissions from the left-hand region while replacing its range with the intersection of the region range and a user-specified `RangeType`. The nearby TODO notes a type-design mismatch: `CoreFileMemoryRanges` is not yet using the same LLDB range abstraction, so intersection is handled through this adapter.

`GetUserSpecifiedCoreFileSaveRanges(Process &, const MemoryRegionInfos &, const SaveCoreOptions &, CoreFileMemoryRanges &)`: static file-local helper that reads `options.GetCoreFileMemoryRanges()`, returns immediately if empty, then intersects user-requested ranges with actual process memory regions. For each process region with an intersecting option entry, it adds either the direct region or an intersected region, always with dirty-page preference enabled.

`Process::CalculateCoreFileSaveRanges(...)`: public helper for core-save plugins. It fetches process memory regions via `GetMemoryRegions`, validates that regions exist and that the save style is not `eSaveCoreUnspecified`, layers user-specified ranges, stack-pointer ranges, dynamic-loader ranges, and style-specific ranges into `ranges`, then validates/finalizes the result with `CoreFileMemoryRanges::FinalizeCoreFileSaveRanges()`.

`Process::CalculateCoreFileThreadList(...)`: filters the process visible thread list (`m_thread_list.Threads()`) through `SaveCoreOptions::ShouldThreadBeSaved(tid)` and returns the selected `ThreadSP` vector. Because `ShouldThreadBeSaved` returns true when no explicit thread set exists, this function returns all visible threads by default.

`Process::SetAddressableBitMasks(AddressableBits)`: converts low-memory and high-memory addressable-bit counts into LLDB address masks with `AddressableBits::AddressableBitToMask`. Nonzero low-memory bits update both code and data masks; nonzero high-memory bits update both highmem code and highmem data masks. If both counts are zero, the function leaves existing masks unchanged.

## Control Flow

Core range calculation proceeds as follows:

1. Query all memory regions into a local `MemoryRegionInfos regions`.
2. Read `SaveCoreStyle core_style = options.GetStyle()`.
3. Fail fast if region query fails, if no regions are returned, or if the style remains `eSaveCoreUnspecified`.
4. Always add user-specified memory ranges first, if any were supplied.
5. Initialize `stack_ends` to track stack regions already saved or intentionally excluded.
6. Unless the style is fully custom with no specified threads, save stack-pointer-derived ranges and dynamic-loader ranges. For `eSaveCoreCustomOnly` with specified threads, this still records selected thread stacks and dynamic loader sections.
7. Dispatch by style:
   - `eSaveCoreCustomOnly`: no additional region sweep.
   - `eSaveCoreFull`: add all readable regions not already represented by stack ends.
   - `eSaveCoreDirtyOnly`: add dirty pages from non-stack-end regions, or fall back to writable regions if no dirty-page metadata is available.
   - `eSaveCoreStackOnly`: add stack-classified regions not already represented by stack ends.
8. Return an error if no ranges were collected.
9. Finalize ranges, which sorts and merges compatible overlaps and can reject incompatible overlapping permissions.

The extra `if (err.Fail())` after the switch is effectively redundant in this visible code because `err` is not reassigned after the initial `GetMemoryRegions` check.

## State And Data Mutations

`CoreFileMemoryRanges &ranges` is an output accumulator mutated by `Append` calls in helpers defined earlier in the file and by helpers in this chunk. The function does not clear it before use, so callers are responsible for passing a fresh or intentionally pre-populated collection. Finalization may sort, merge, and erase entries.

`std::set<addr_t> stack_ends` is local to `CalculateCoreFileSaveRanges`. Earlier helpers populate it with the end addresses of stack-pointer-derived regions. This chunk uses it to avoid re-adding whole stack memory regions that have already been represented by tighter stack ranges.

`CalculateCoreFileThreadList` reads `m_thread_list`, the process thread list potentially mediated by OS plugins, and does not mutate thread state.

`SetAddressableBitMasks` mutates process address mask state through `SetCodeAddressMask`, `SetDataAddressMask`, `SetHighmemCodeAddressMask`, and `SetHighmemDataAddressMask`. The backing fields and user-settings fallback behavior are defined earlier in `Process.cpp` and in `Process.h`.

## Dependencies

Visible dependencies include:

- `lldb_private::Process` memory APIs: `GetMemoryRegions`, `GetMemoryRegionInfo`, `GetDynamicLoader`, `GetThreadList`, and address-mask setters.
- `SaveCoreOptions`: provides save style, explicit memory ranges, explicit-thread detection, and per-thread inclusion policy.
- `MemoryRegionInfo` and `MemoryRegionInfos`: provide ranges, permissions, dirty-page metadata, page size, stack classification, and writable/readable predicates.
- `CoreFileMemoryRanges`: stores `CoreFileMemoryRange` entries and finalizes/validates overlaps.
- `RangeVector`/`RangeDataVector` behavior: `FindEntryThatIntersects`, `Append`, `Sort`, merge and erase behavior indirectly constrain correctness.
- `DynamicLoader::CalculateDynamicSaveCoreRanges`, used before this chunk, supplies TLS/dynamic-loader ranges that this chunk includes through the main calculation path.
- `ThreadList`, `ThreadSP`, and `Thread::GetID`, used to produce the saved thread list.
- `AddressableBits`, used to translate metadata from object files, remote stubs, or core notes into process address masks.

## Risks And Edge Cases

Only one user-specified range entry is considered per process memory region via `FindEntryThatIntersects`. If multiple disjoint user-requested ranges intersect the same process region, this chunk does not visibly iterate over all intersections.

The `Intersect` helper preserves permissions but not other `MemoryRegionInfo` attributes such as dirty-page list, page size, stack classification, name, or backing metadata. Because `AddRegion(..., true, ...)` may try dirty pages, intersected custom ranges might lose dirty-page optimization unless those attributes survive default construction elsewhere.

`GetUserSpecifiedCoreFileSaveRanges` includes a `Process &process` parameter but does not use it in this chunk. This may be legacy shape or symmetry with other helpers.

`stack_ends` de-duplication uses only region end addresses. This is a compact heuristic that works with the stack-pointer range construction earlier, but two unrelated regions sharing an end address would be treated as already represented.

For `eSaveCoreCustomOnly` without specified threads, stack-pointer and dynamic-loader discovery is skipped entirely. User-specified memory ranges are still considered. This is intentional per the comment, but it means TLS/dynamic-loader sections are not automatically included in a purely custom memory-only dump.

If user-specified ranges plus automatic stack/dynamic/style ranges overlap with different permissions, finalization can fail. That failure is deferred until all ranges have been appended.

`CalculateCoreFileThreadList` assumes thread pointers yielded by `m_thread_list.Threads()` are valid; unlike the stack helper in the previous chunk, it does not null-check before dereferencing.

`SetAddressableBitMasks` ignores zero values rather than clearing masks. Passing `{0, 0}` or a zero in one half means "no update" for that half, not "remove mask".

## Unresolved Cross-Chunk References

The behavior of `AddRegion`, `AddDirtyPages`, `SaveOffRegionsWithStackPointers`, `SaveDynamicLoaderSections`, `GetCoreFileSaveRangesFull`, and `GetCoreFileSaveRangesDirtyOnly` is defined immediately before this chunk and is required to understand exact memory-range composition.

The caller path from `Process::SaveCore(...)`, plugin-specific core writers, and `SaveCoreOptions::GetMemoryRegionsToSave()` are outside this chunk; they determine whether `ranges` is fresh, whether option validation has already run, and how finalized ranges are consumed.

The exact semantics of `RangeVector::FindEntryThatIntersects`, `RangeType::Intersect`, and `RangeDataVector::Append` are external utility behavior and determine how partial and duplicate ranges are represented before finalization.

The address-mask setter implementations and mask lookup functions earlier in `Process.cpp` determine how `SetAddressableBitMasks` interacts with process properties such as virtual/highmem addressable bits.
