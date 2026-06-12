# Research: sources/gcc/gcc/bitmap.cc

## Purpose
`bitmap.cc` is the implementation of GCC’s dynamic sparse bitmap facility declared in `bitmap.h`. It manages allocation, linked-list and splay-tree representations, bit-level mutation/query operations, set algebra, debugging/statistics output, and embedded selftests for the bitmap subsystem.

## Important APIs/data structures
- Global state:
  - `mem_alloc_description<bitmap_usage> bitmap_mem_desc`
  - `bitmap_obstack bitmap_default_obstack`
  - `bitmap_element bitmap_zero_bits`
  - `bitmap_head::crashme`
  - `bitmap_ggc_free` freelist for GC-allocated elements
- Allocation and lifetime helpers:
  - `bitmap_register`
  - `bitmap_obstack_initialize`, `bitmap_obstack_release`
  - `bitmap_alloc`, `bitmap_gc_alloc`, `bitmap_obstack_free`
  - Internal freelist helpers `bitmap_elem_to_freelist`, `bitmap_element_allocate`, `bitmap_elt_clear_from`
- Representation management:
  - `bitmap_list_view`, `bitmap_tree_view`
  - Internal list helpers: `bitmap_list_link_element`, `bitmap_list_unlink_element`, `bitmap_list_find_element`
  - Internal tree helpers: `bitmap_tree_splay`, `bitmap_tree_link_element`, `bitmap_tree_unlink_element`, `bitmap_tree_find_element`, `bitmap_tree_listify_from`
- Core bit operations:
  - `bitmap_set_bit`, `bitmap_clear_bit`, `bitmap_bit_p`
  - `bitmap_set_range`, `bitmap_clear_range`
  - `bitmap_set_aligned_chunk`, `bitmap_get_aligned_chunk`
  - `bitmap_count_bits`, `bitmap_count_unique_bits`, `bitmap_first_set_bit`, `bitmap_clear_first_set_bit`, `bitmap_last_set_bit`, `bitmap_single_bit_set_p`
- Set algebra:
  - `bitmap_and`, `bitmap_and_into`, `bitmap_and_compl`, `bitmap_and_compl_into`, `bitmap_compl_and_into`
  - `bitmap_ior`, `bitmap_ior_into`, `bitmap_ior_into_and_free`
  - `bitmap_xor`, `bitmap_xor_into`
  - `bitmap_ior_and_into`, `bitmap_ior_and_compl`, `bitmap_ior_and_compl_into`
  - `bitmap_equal_p`, `bitmap_intersect_p`, `bitmap_intersect_compl_p`, `bitmap_hash`
- Diagnostics and validation:
  - `debug_bitmap`, `debug_bitmap_file`, `bitmap_print`, `dump_bitmap_statistics`
  - `selftest::bitmap_cc_tests`

## Control flow
- Allocation path:
  - Bitmap heads are registered for statistics via `bitmap_register`.
  - Element allocation prefers an obstack-local freelist when `head->obstack` is non-null; otherwise it uses a global GGC freelist.
  - Clearing releases suffixes of element chains to freelists in batches.
- Representation path:
  - A bitmap can exist in linked-list form or splay-tree form.
  - List view supports efficient ordered traversal and bulk set operations.
  - Tree view supports faster random access; tree search uses `bitmap_tree_splay` to move the accessed node toward the root.
  - `bitmap_list_view` and `bitmap_tree_view` convert between forms when operations need a specific representation.
- Bit mutation/query path:
  - `bitmap_set_bit` and `bitmap_clear_bit` locate or materialize the target `bitmap_element` and update its bit word.
  - Empty elements are removed when operations clear all their bits.
  - Range and aligned-chunk operations coalesce work across element/word boundaries rather than only bit-by-bit updates.
- Set algebra path:
  - Logical operators walk the sorted linked-list structure of the source bitmaps, matching element indices and building or editing destination elements.
  - `_into` variants mutate the first operand in place; three-operand forms preserve sources.
  - Composite operations such as `A | (B & ~C)` avoid materializing intermediate bitmaps.
- Validation/debug path:
  - Debug printers emit human-readable set contents.
  - `dump_bitmap_statistics` reports accumulated allocation/search metrics when statistics gathering is enabled.
  - Under `CHECKING_P`, `bitmap_cc_tests` runs selftests for allocation, range setting, bit clearing, copying, single-bit detection, and aligned chunk access.

## Dependencies
- Includes `bitmap.h` for public types/APIs and `selftest.h` for embedded checks.
- Uses GCC allocation/runtime facilities such as obstacks, GGC allocation, GTY-generated support (`gt-bitmap.h`), and memory statistics infrastructure (`mem_usage`, `mem_alloc_description` via declarations in headers).
- Depends on GCC core support from `config.h`, `system.h`, and `coretypes.h`.

## Integration points
- This file is the backing implementation for nearly every consumer of `bitmap.h` across dataflow, alias analysis, dominance, liveness, and other set-heavy passes.
- The allocation strategy integrates with both region-style obstacks and GCC garbage collection, letting callers pick persistence and locality behavior.
- Selftests are compiled into GCC checking builds, making the file part of the project’s internal validation surface.
- The debug and statistics hooks integrate with compiler diagnostics and memory-accounting infrastructure.

## Risks
- The dual list/tree representation increases invariant complexity: operations that assume list form must not run on tree-form bitmaps without conversion.
- Iterator and mutation interactions are delicate. The header documents restrictions on modifying a bitmap during iteration, and this implementation relies on those invariants.
- The freelist structure is optimized for batched release, but bugs in `prev`/`next` handling could corrupt many bitmaps sharing the same obstack.
- Statistics accounting is conditional; code paths must remain correct both with and without `GATHER_STATISTICS`.
- Tree-form operations are amortized efficient but can still degrade to linear behavior in worst cases.
- The selftest `test_aligned_chunk` uses `2 ^ num_bits` as the loop limit, which is bitwise XOR rather than exponentiation. That weakens the intended coverage signal for chunk-width testing.

## Test/build signals
- `#include "gt-bitmap.h"` shows the file participates in GCC’s GTY-generated GC/PCH build pipeline.
- `selftest::bitmap_cc_tests` provides in-file checking-build coverage for key APIs.
- `dump_bitmap_statistics` and descriptor registration show explicit support for memory instrumentation builds.
- The file exports the full symbol surface declared in `bitmap.h`, so successful linkage of bitmap-using passes is a strong build signal for this implementation.
