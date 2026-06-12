# Research: sources/gcc/gcc/hosthooks-def.h

## Purpose
Provides the default macro-based initializer for the `host_hooks` table, selecting generic or `mmap`-aware implementations for PCH-related host services.

## Important APIs/data structures
- Selection macros: `HOST_HOOKS_EXTRA_SIGNALS`, `HOST_HOOKS_GT_PCH_GET_ADDRESS`, `HOST_HOOKS_GT_PCH_USE_ADDRESS`, `HOST_HOOKS_GT_PCH_ALLOC_GRANULARITY`.
- External hook declarations: `default_gt_pch_get_address`, `default_gt_pch_use_address`, `default_gt_pch_alloc_granularity`, `mmap_gt_pch_get_address`, `mmap_gt_pch_use_address`.
- Aggregate initializer macro: `HOST_HOOKS_INITIALIZER`.

## Control flow
Preprocessor branching chooses `mmap`-based or default PCH address hooks based on `HAVE_MMAP_FILE`, then `HOST_HOOKS_INITIALIZER` expands to a positional initializer matching `struct host_hooks`.

## Dependencies
- Includes `hooks.h` because `HOST_HOOKS_EXTRA_SIGNALS` defaults to `hook_void_void`.
- Depends on `hosthooks.h`'s struct layout, though it does not include it directly.

## Integration points
- Consumed by `host-default.cc` and any host-specific translation unit that wants the stock hook wiring.
- Bridges generic hooks (`hook_void_void`) with host PCH memory-mapping helpers.

## Risks
- The initializer is positional, so any change to `struct host_hooks` requires a matching edit here.
- Macro use makes it easy for a host port to override pieces inconsistently if declarations and definitions diverge.

## Test/build signals
- No tests in this header.
- Compile-time consistency with `hosthooks.h` and link-time availability of the selected hook functions are the practical checks.
