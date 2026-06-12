# Research: sources/gcc/gcc/config/i386/host-cygwin.cc

## Purpose
This host-support source customizes GCC precompiled-header (PCH) address reservation behavior for Cygwin hosts. It overrides the generic host hooks that choose a reusable virtual address for mapped PCH data and the allocation granularity used for reservations.

## Important APIs/data structures
- `cygwin_gt_pch_alloc_granularity()`
- `cygwin_gt_pch_get_address(size_t, int)`
- `HOST_HOOKS_GT_PCH_GET_ADDRESS`
- `HOST_HOOKS_GT_PCH_ALLOC_GRANULARITY`
- `host_hooks`

## Control flow
1. Defines a fixed virtual-address granularity constant `0x10000`.
2. `cygwin_gt_pch_alloc_granularity` returns that granularity.
3. `cygwin_gt_pch_get_address` records the current file offset, ensures the backing PCH file is at least as large as the requested mapping via `ftruncate`, mmaps the file privately to let the kernel choose a likely reusable address, unmaps it immediately, restores the original file offset, and returns the candidate base pointer.
4. Failures in `lseek` or `ftruncate` are fatal errors.

## Dependencies
- Depends on host hook infrastructure (`hosthooks.h`, `hosthooks-def.h`) and diagnostics.
- Uses POSIX file/mmap primitives as provided by Cygwin.

## Integration points
- Used during GCC PCH save/load on Cygwin hosts.
- Coordinates with generic PCH relocation logic that prefers stable mapping addresses across compiler invocations.

## Risks
- PCH correctness depends on address stability; poor address selection can force relocation or invalidate assumptions.
- Cygwin-specific file-size constraints are encoded explicitly here and could drift from actual runtime behavior.
- Fatal error paths mean this code directly affects compiler usability when PCH is enabled.

## Test/build signals
- Host build success is one signal.
- Practical validation comes from PCH creation/reuse tests on Cygwin, especially with large PCH files and repeated compiler invocations.
