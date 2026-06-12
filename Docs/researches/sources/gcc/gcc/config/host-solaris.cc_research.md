# Research: sources/gcc/gcc/config/host-solaris.cc

## Purpose
This file provides Solaris host hooks for PCH placement, with extra logic to compensate for older Solaris versions ignoring the requested `mmap` address unless `MAP_FIXED` is used. It adds a probing helper before deciding whether to retry with a fixed mapping.

## Important APIs/data structures
The notable helper is `mmap_fixed`, which wraps `mmap`, `mincore`, and optional `MAP_FIXED` retry logic. The exported PCH hooks are `sol_gt_pch_get_address` and `sol_gt_pch_use_address`, backed by architecture-specific `TRY_EMPTY_VM_SPACE` values and a final `host_hooks` object.

## Control flow
`mmap_fixed` first attempts a normal mapping. If the kernel returns a different address, it unmaps that result, probes the desired range page-by-page with `mincore`, and retries with `MAP_FIXED` only if the range appears unused. The PCH get/use hooks simply call this helper for discovery and reuse, treating exact-address success as the only usable outcome. `size == 0` is the standard no-load case.

## Dependencies
Dependencies include GCC host-hook headers, Solaris `caddr_t`, `mincore`, `getpagesize`, and `errno` behavior. The code also assumes page-granularity probing is reliable enough to detect whether forced mapping is safe.

## Integration points
The file integrates with GCC’s PCH subsystem via host hooks, but its distinctive integration point is Solaris VM behavior before Solaris 11. That compatibility logic is fully encapsulated in `mmap_fixed`.

## Risks
The `mincore` probe is an OS-specific heuristic and could misbehave if Solaris VM semantics change. Forced mappings are inherently risky because they can overwrite assumptions about address-space occupancy. Maintenance risk is higher than in the simpler BSD host files because the probing logic is nontrivial.

## Test/build signals
Successful host builds and PCH tests on both older and newer Solaris hosts are the main signals. A good regression target is the case where normal `mmap` returns a different address but the probed range is actually free, because that is the path this file uniquely repairs.
