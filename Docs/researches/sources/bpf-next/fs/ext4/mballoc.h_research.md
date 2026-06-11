# Research: sources/bpf-next/fs/ext4/mballoc.h

Source group: `group-003573-565b9cc79445`
Grouped report: `Docs/researches/groups/group-003573-565b9cc79445_research.md`

## `sources/bpf-next/fs/ext4/mballoc.h`
Purpose: public/private interface and core data structures for ext4 multiblock allocation. It defines allocator defaults, request/PA/free-extent representations, locality-group state, and exported helpers.

Important symbols/configuration:
- Defaults: `MB_DEFAULT_MAX_TO_SCAN`, `MB_DEFAULT_MIN_TO_SCAN`, `MB_DEFAULT_STREAM_THRESHOLD`, `MB_DEFAULT_ORDER2_REQS`, `MB_DEFAULT_GROUP_PREALLOC`, `MB_DEFAULT_LINEAR_LIMIT`, `MB_DEFAULT_LINEAR_SCAN_THRESHOLD`, `MB_DEFAULT_BEST_AVAIL_TRIM_ORDER`.
- `MB_NUM_ORDERS(sb)` defines buddy depth from block size.
- Key structs:
  - `ext4_free_data`: deferred-frees tracked in both sb list and group RB tree.
  - `ext4_prealloc_space`: inode or locality-group PA, with dual membership (`inode_node` or `lg_list`) and group list linkage.
  - `ext4_free_extent`: logical/group/start/len tuple in cluster units.
  - `ext4_locality_group`: per-CPU PA buckets guarded by `lg_mutex` and `lg_prealloc_lock`.
  - `ext4_allocation_context`: full allocator working set, including original/goal/best/final extents, scan counters, folio pins, chosen PA, and LG binding.
  - `ext4_buddy`: live view of one group’s bitmap/buddy folios and metadata.
- Inline helpers:
  - `ext4_grp_offs_to_block()` converts group-relative allocation results to fs block numbers.
  - `extent_logical_end()` and `pa_logical_end()` avoid overflow by using `loff_t`.

Dependencies:
- Pulls in ext4 core headers plus quota, buffer_head, block layer, proc/seq, folio/page cache, mutex, journal definitions.
- The header assumes types and enums from `ext4.h` such as `EXT4_MB_NUM_CRS`, cluster conversion macros, and `ext4_group_info`.

Integration role:
- Serves as the structural contract between `mballoc.c` and the rest of ext4.
- Declares `ext4_mballoc_query_range()` and `ext4_mb_mark_context()`, plus KUnit-visible test entrypoints when enabled.
- Encodes the allocator’s cluster-based abstraction boundary; much of `mballoc.c` operates in clusters, with conversions centralized through macros/helpers.

Risks:
- `ext4_prealloc_space` is overloaded for two ownership models; misuse of the unioned node/lock fields would corrupt either inode RB trees or LG lists.
- `ext4_allocation_context` is stateful and partially self-mutating; fields like `ac_g_ex`, `ac_b_ex`, `ac_f_ex`, and `ac_orig_goal_len` have distinct meanings that are easy to conflate.
- Unit conventions matter: several fields are cluster-based while logical offsets are block-based.

Study notes:
- Use this header as the map for reading `mballoc.c`; nearly every major algorithm manipulates `ext4_allocation_context`, `ext4_prealloc_space`, or `ext4_buddy`.
- The comments on locality groups and PA hash sizing explain why `PREALLOC_TB_SIZE` is order-bucketed rather than size-exact.
