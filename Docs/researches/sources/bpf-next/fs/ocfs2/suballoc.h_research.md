# Research: sources/bpf-next/fs/ocfs2/suballoc.h

Source group: `group-003647-08aa17123e39`
Grouped report: `Docs/researches/groups/group-003647-08aa17123e39_research.md`

## `sources/bpf-next/fs/ocfs2/suballoc.h`
- Purpose: public interface and state carrier for the suballocator code.
- Important symbols: `group_search_t`, `struct ocfs2_alloc_context`, allocation modes (`OCFS2_AC_USE_LOCAL`, `...MAIN`, `...INODE`, `...META`, `...MAIN_DISCONTIG`), and helpers such as `ocfs2_alloc_context_bits_left()`, `ocfs2_which_suballoc_group()`, and `ocfs2_is_cluster_bitmap()`.
- API surface: reservation helpers (`ocfs2_reserve_new_metadata`, `ocfs2_reserve_new_inode`, `ocfs2_reserve_clusters`), claim helpers, free/release helpers, descriptor readers/validators, allocator locking, inode-bit testing, and two-phase inode-location routines.
- Integration role: this is the contract used by inode, extent, localalloc, and truncate/recovery code when they need reserved allocator state carried across transactions.
- Risks: `ac_find_loc_only` / `ac_find_loc_priv` are explicitly hacky ordering support for delayed inode placement; callers must pair reservation and cleanup carefully because `ac_inode`, locks, and buffer refs live inside the context.
