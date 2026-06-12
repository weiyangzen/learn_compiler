# Research: sources/gcc/gcc/ggc-internal.h

## Purpose

`ggc-internal.h` is the private interface shared by GCC garbage-collector implementations and nearby subsystems such as `stringpool.cc`. It declares root-marking hooks, stringpool/PCH entry points, collector-overhead/statistics helpers, and the opaque PCH state type used by both `ggc-common.cc` and collector backends.

## Important APIs/data structures

- Root and stringpool hooks:
  - `ggc_mark_roots`
  - `ggc_mark_stringpool`
  - `ggc_purge_stringpool`
  - `gt_pch_save_stringpool`
  - `gt_pch_fixup_stringpool`
  - `gt_pch_restore_stringpool`
  - `gt_pch_p_S`
- PCH collector interface using opaque `struct ggc_pch_data`:
  - `init_ggc_pch`
  - `ggc_pch_count_object`
  - `ggc_pch_total_size`
  - `ggc_pch_this_base`
  - `ggc_pch_alloc_object`
  - `ggc_pch_prepare_write`
  - `ggc_pch_write_object`
  - `ggc_pch_finish`
  - `ggc_pch_read`
- Overhead/statistics helpers:
  - `ggc_record_overhead`
  - `ggc_free_overhead`
  - `ggc_prune_overhead_list`
  - `ggc_get_size`
  - `ggc_print_common_statistics`
- `ggc_statistics`: common statistics base structure that collector-specific implementations may extend.

## Control flow

The header itself is declarative. It defines the call protocol used by the implementation files:

1. Common code calls `ggc_mark_roots` and stringpool hooks during collection.
2. Common PCH code drives the opaque `ggc_pch_data` lifecycle from `init_ggc_pch` through `ggc_pch_finish` and `ggc_pch_read`.
3. Collector implementations report per-object size and optional overhead tracking through the declared hooks.

## Dependencies

- Uses `FILE *`, `gt_pointer_operator`, and memory-stat macros from surrounding GCC headers included before or after it.
- Relies on generated root/pointer walkers and the stringpool implementation to provide the declared external symbols.

## Integration points

- Included by `ggc-common.cc` and collector backends such as `ggc-page.cc`.
- Forms the seam between collector-independent PCH logic and collector-specific storage layout logic.
- The stringpool declarations connect normal GC traversal with special handling for interned identifiers and PCH save/restore.

## Risks

- This is a private but central ABI within GCC's memory-management subsystem. Signature drift between declarations and collector/common implementations would break compilation or, worse, corrupt PCH restore.
- The opaque `ggc_pch_data` contract relies on a strict lifecycle; partial implementations would fail only at runtime.
- `ggc_get_size` is used in generic helpers like `ggc_realloc`, so incorrect collector implementations propagate broadly.

## Test/build signals

- Most issues appear as compile/link errors across GC implementation files because this header is the shared declaration surface.
- PCH round-trip tests and GC selftests indirectly validate that the declared hooks are all implemented coherently.
- Statistics-related declarations matter only in builds enabling memory accounting, so coverage should include both lean and stats-enabled configurations.
