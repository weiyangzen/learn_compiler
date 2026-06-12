# Research: sources/gcc/gcc/config/host-hpux.cc

## Purpose
This file provides HP-UX host hooks for precompiled-header address management. It exists because HP-UX cannot reliably honor a requested base for private file mappings, so GCC must sometimes allocate anonymous memory and copy PCH bytes manually.

## Important APIs/data structures
The key helpers are `hpux_gt_pch_get_address` and `hpux_gt_pch_use_address`, selected through `HOST_HOOKS_GT_PCH_GET_ADDRESS` and `HOST_HOOKS_GT_PCH_USE_ADDRESS`. `TRY_EMPTY_VM_SPACE` varies across 32-bit and 64-bit `hppa` and `ia64` hosts. The file exports `host_hooks`.

## Control flow
Discovery privately mmaps the file at a preferred address, unmaps it, and returns the candidate base. Reuse first tries a private file mapping and succeeds only if the returned address matches the requested base. If that fails, it anonymous-maps exactly at `base`, seeks the file, and copies the PCH bytes into the mapping by repeated `read` calls. `size == 0` short-circuits to `-1`.

## Dependencies
This code depends on GCC host headers, OS `mmap`/`lseek`/`read` APIs, and the `MIN`/`SSIZE_MAX` helpers available through GCC system headers.

## Integration points
The implementation integrates directly with GCC’s PCH loader through the host hook table. Its fallback path is specifically designed to compensate for HP-UX mmap limitations without forcing generic PCH code to know about the platform.

## Risks
Manual copying is slower and more failure-prone than direct file mapping, and partial read failures can leave the mapping populated with incomplete data. The comments acknowledge this performance penalty and imply that PCH correctness depends on the file being immutable after creation.

## Test/build signals
Expected signals are successful GCC host builds on HP-UX and PCH tests that validate both direct-map and copy-in fallback paths. Because address equality is central here, regression tests should stress large PCH files and different address-space models.
