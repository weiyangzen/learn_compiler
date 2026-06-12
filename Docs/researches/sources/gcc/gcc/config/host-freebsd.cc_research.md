# Research: sources/gcc/gcc/config/host-freebsd.cc

## Purpose
This file defines FreeBSD host hooks for GCC precompiled-header placement. It picks a likely free address range, tries to map PCH data there, and falls back to anonymous memory when the file cannot be mapped at the requested base.

## Important APIs/data structures
The main static helpers are `freebsd_gt_pch_get_address` and `freebsd_gt_pch_use_address`. `TRY_EMPTY_VM_SPACE` selects a preferred virtual address on `__amd64__`, and the file exports `const struct host_hooks host_hooks = HOST_HOOKS_INITIALIZER`.

## Control flow
Address discovery mmaps the file privately, unmaps it, and returns the chosen base if successful. Reuse first attempts direct file mapping at `base`; if that fails, it allocates anonymous memory and returns `0` to tell the caller that the address exists but the PCH bytes still need to be read manually. A `size == 0` call is treated as a no-load signal and returns `-1`.

## Dependencies
The code depends on GCC host-hook infrastructure in `hosthooks.h` and `hosthooks-def.h`, plus BSD `mmap` behavior and `MAP_ANONYMOUS`.

## Integration points
It integrates with GCC’s generic PCH loader through the host hook macros and the `host_hooks` instance. The special return value `0` is part of that contract and tells the caller to populate the anonymous mapping itself.

## Risks
The implementation assumes a simple FreeBSD mmap model and does not inspect ASLR state or page alignment beyond what the host kernel enforces. Incorrect interpretation of the `0/1/-1` contract would produce subtle PCH corruption or load failures.

## Test/build signals
Signals include successful host compilation and FreeBSD PCH tests where a direct map and the anonymous fallback both behave correctly. The presence of a concrete `host_hooks` object is also a compile/link integration signal.
