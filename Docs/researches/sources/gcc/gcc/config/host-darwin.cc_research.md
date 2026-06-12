# Research: sources/gcc/gcc/config/host-darwin.cc

## Purpose
This file provides Darwin host hooks for GCC’s precompiled-header memory mapping logic. Its job is to find and reuse a stable virtual-memory address range for PCH files on macOS hosts despite ASLR and architecture-specific page-size differences.

## Important APIs/data structures
The two exported hook functions are `darwin_gt_pch_get_address` and `darwin_gt_pch_use_address`. Important constants are `PAGE_SZ` and `TRY_EMPTY_VM_SPACE`, both selected per host architecture. The implementation uses `mmap`, `munmap`, `lseek`, `read`, `MAP_FIXED`, and `MAP_ANON`.

## Control flow
`darwin_gt_pch_get_address` first tries to map the desired region exactly, then retries without `MAP_FIXED`, then performs a final buffered retry to improve the odds of finding a large free range. `darwin_gt_pch_use_address` either maps the PCH at the requested address, accepts a kernel-relocated mapping, or falls back to anonymous mapping plus manual file reads. Both paths special-case `size == 0` as a no-load cleanup signal.

## Dependencies
This implementation depends on the declarations in [host-darwin.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/host-darwin.h), standard GCC host headers, and Darwin `mmap` semantics. It also expects page-aligned offsets and uses `gcc_checking_assert` for that invariant.

## Integration points
The functions are wired into GCC host hooks through `HOST_HOOKS_GT_PCH_GET_ADDRESS` and `HOST_HOOKS_GT_PCH_USE_ADDRESS`. They integrate with GCC’s PCH reader/writer code, which assumes stable addresses matter because relocation at PCH read time is limited.

## Risks
The logic is OS- and kernel-behavior-sensitive. Differences in ASLR, page size, or buggy `mmap` return behavior can break determinism or force slow manual reads. Error handling is intentionally narrow and reports failure late, so memory-layout changes in new Darwin releases are a primary maintenance risk.

## Test/build signals
Successful host compilation and PCH-enabled GCC bootstrap on Darwin are the main signals. Functional tests should cover PCH creation/reuse on x86_64 and aarch64 Darwin, especially large C++/ObjC PCH files where address-space pressure matters.
