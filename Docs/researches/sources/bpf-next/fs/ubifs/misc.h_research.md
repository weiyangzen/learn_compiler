# Research: sources/bpf-next/fs/ubifs/misc.h

Source group: `group-003677-407f82441c48`
Grouped report: `Docs/researches/groups/group-003677-407f82441c48_research.md`

## `sources/bpf-next/fs/ubifs/misc.h`
- Purpose: central inline helper header for common UBIFS flag checks, object accessors, lock wrappers, index-node sizing, and small state transitions.
- Important symbols: znode flag testers (`ubifs_zn_dirty()`, `ubifs_zn_obsolete()`, `ubifs_zn_cow()`), `ubifs_wake_up_bgt()`, `ubifs_tnc_find_child()`, `ubifs_inode()`, compressor helpers, `ubifs_wbuf_sync()`, `ubifs_add_dirt()`, `ubifs_return_leb()`, `ubifs_idx_node_sz()`, `ubifs_idx_branch()`, `ubifs_tnc_lookup()`, and lprops lock helpers.
- Dependencies: relies on broader UBIFS types and globals such as `ubifs_compressors`, `lp_mutex`, journal write-buffer APIs, key/hash length fields, and Linux device encoding helpers.
- Integration role: these are low-level building blocks consumed throughout the UBIFS codebase to keep frequent operations cheap and consistent.
- Risks: several helpers encode invariants only via `ubifs_assert()`, so misuse in non-debug builds may be silent; `ubifs_idx_node_sz()` and branch arithmetic must stay consistent with the on-flash index format.
- Study notes: `ubifs_release_lprops()` asserts `empty_lebs` remains within bounds; `ubifs_next_log_lnum()` wraps within the fixed log area; `ubifs_xattr_max_cnt()` derives a mount-time limit from half an LEB.
