# Research: sources/gcc/gcc/config/host-netbsd.cc

## Purpose
This file supplies NetBSD host hooks for PCH address handling. It tries to reserve a fixed virtual address with `MAP_FIXED` and, if reuse fails, falls back to anonymous mapping while asking the caller to load the bytes.

## Important APIs/data structures
The core helpers are `netbsd_gt_pch_get_address` and `netbsd_gt_pch_use_address`. `TRY_EMPTY_VM_SPACE` varies by NetBSD host architecture, and the file exports a `host_hooks` instance initialized from the configured hook macros.

## Control flow
Address discovery uses `MAP_FIXED` immediately, treating inability to map at the chosen address as failure. Reuse again requests a fixed file mapping at `base`; if that cannot be satisfied, it allocates anonymous memory at the same base and returns `0` so the caller can read the PCH contents. `size == 0` returns `-1`.

## Dependencies
The code depends on GCC host-hook headers and NetBSD `mmap` semantics, especially support for `MAP_FIXED` and `MAP_ANONYMOUS`.

## Integration points
Integration is through GCC’s host hook table and the PCH load protocol, where `1` means fully mapped, `0` means allocated but not populated, and `-1` means failure.

## Risks
Using `MAP_FIXED` aggressively can be fragile if NetBSD VM policies or address-space layouts change. The implementation also assumes the chosen `TRY_EMPTY_VM_SPACE` values remain safe across host variants.

## Test/build signals
Signals include successful host compilation and NetBSD PCH tests that validate both fixed mapping and anonymous fallback behavior. Architecture-specific smoke tests matter because the preferred address differs across SPARC64, LP64, MIPS, VAX, ARM, and other hosts.
