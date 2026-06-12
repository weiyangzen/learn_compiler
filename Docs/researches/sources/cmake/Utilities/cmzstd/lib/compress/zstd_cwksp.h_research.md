# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_cwksp.h

## Purpose
This header implements zstd’s internal compression workspace allocator: a single-buffer arena that packs objects, tables, aligned scratch buffers, init-once buffers, and generic buffers while preserving reuse and sanitizer friendliness.

## Important APIs/Data Structures
- `ZSTD_cwksp` tracks the owned buffer and its moving boundaries: `objectEnd`, `tableEnd`, `tableValidEnd`, `allocStart`, `initOnceStart`, `phase`, `allocFailed`, and static/dynamic ownership.
- `ZSTD_cwksp_alloc_phase_e` encodes the required allocation order: objects, aligned-init-once, aligned, then buffers.
- Sizing/alignment helpers: `ZSTD_cwksp_align()`, `ZSTD_cwksp_alloc_size()`, `ZSTD_cwksp_aligned_alloc_size()`, `ZSTD_cwksp_aligned64_alloc_size()`, `ZSTD_cwksp_slack_space_required()`, `ZSTD_cwksp_bytes_to_align_ptr()`.
- Reservation APIs: `ZSTD_cwksp_reserve_buffer()`, `ZSTD_cwksp_reserve_aligned_init_once()`, `ZSTD_cwksp_reserve_aligned64()`, `ZSTD_cwksp_reserve_table()`, `ZSTD_cwksp_reserve_object()`, `ZSTD_cwksp_reserve_object_aligned()`.
- Lifecycle/state APIs: `ZSTD_cwksp_init()`, `ZSTD_cwksp_create()`, `ZSTD_cwksp_free()`, `ZSTD_cwksp_move()`, `ZSTD_cwksp_clear()`, `ZSTD_cwksp_clear_tables()`, `ZSTD_cwksp_clean_tables()`, `ZSTD_cwksp_mark_tables_dirty()`, `ZSTD_cwksp_mark_tables_clean()`.
- Capacity checks: `ZSTD_cwksp_available_space()`, `ZSTD_cwksp_check_available()`, `ZSTD_cwksp_check_too_large()`, `ZSTD_cwksp_check_wasteful()`, `ZSTD_cwksp_bump_oversized_duration()`.

## Control Flow
- Initialization starts with `ZSTD_cwksp_init()` or `ZSTD_cwksp_create()`, which set boundaries and then call `ZSTD_cwksp_clear()` to establish the reusable state.
- Allocation from the tail of the workspace goes through `ZSTD_cwksp_reserve_internal()`, which first advances the workspace phase with `ZSTD_cwksp_internal_advance_phase()`, applies ASAN redzones if needed, and then reserves bytes from `allocStart` downward.
- Tables are special: `ZSTD_cwksp_reserve_table()` allocates upward from `tableEnd`, preserving the invariant that table contents remain bounded and can sometimes be reused without memset.
- Reuse flows through `ZSTD_cwksp_mark_tables_dirty()`, `ZSTD_cwksp_clean_tables()`, and `ZSTD_cwksp_clear_tables()`, which decide whether table memory is still valid and how much must be zeroed before the next compression.
- Full-context reuse uses `ZSTD_cwksp_clear()`, which invalidates tail allocations, preserves object allocations, resets phase/alloc pointers, and cooperates with ASAN/MSAN poisoning.

## Dependencies
- Includes allocation hooks from `../common/allocations.h`, core zstd/common macros from `../common/zstd_internal.h`, portability/compiler helpers, and sanitizer-specific intrinsics through those headers.
- Relies on `ZSTD_customMalloc`, `ZSTD_customFree`, `ZSTD_memset`, `DEBUGLOG`, assertions, and build flags like `ZSTD_ADDRESS_SANITIZER` and `ZSTD_MEMORY_SANITIZER`.

## Integration Points
- `ZSTD_CCtx` and other compression objects embed a `ZSTD_cwksp` and allocate nearly all internal state through it.
- Matchfinder tables, entropy workspaces, temporary buffers, block splitter state, and dictionary content storage all depend on the reservation APIs here.
- Workspace-sizing and “too large / wasteful” checks inform higher-level reuse and reallocation policy.

## Risks
- Allocation ordering is strict. Calling a reserve function in the wrong phase fails, and those failures are often signaled only by `allocFailed`/`NULL`.
- The distinction between `tableEnd` and `tableValidEnd` is subtle but essential. If caller code assumes reused table memory is valid when it is not, stale indices can corrupt matchfinding.
- Sanitizer support changes actual reserved size via redzones; any code that manually mirrors allocator math must use the helper functions or risk size mismatches.
- `initOnce` buffers deliberately preserve old contents after first zeroing. Algorithms using them must avoid leaking historical data and must tolerate partially stale memory safely.
- The allocator is header-only with many inline functions, so behavior changes propagate widely and can be difficult to bisect.

## Test/Build Signals
- Heavy use of `assert()` and sanitizer hooks indicates this file is designed to be validated primarily in debug/sanitized builds.
- `ZSTD_cwksp_estimated_space_within_bounds()` and oversize tracking expose explicit checks for workspace estimation accuracy.
- ASAN/MSAN poison/unpoison logic provides strong runtime validation of incorrect reuse patterns when those builds are enabled.
