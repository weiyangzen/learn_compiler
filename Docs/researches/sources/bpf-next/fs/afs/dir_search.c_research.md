# Research: sources/bpf-next/fs/afs/dir_search.c

Source group: `group-003524-13ebfbec8547`
Grouped report: `Docs/researches/groups/group-003524-13ebfbec8547_research.md`

## `sources/bpf-next/fs/afs/dir_search.c`
- **Purpose:** Implements hashed name lookup inside cached AFS directory content.
- **Key symbols:** `afs_dir_hash_name()`, `afs_dir_init_iter()`, `afs_dir_find_block()`, `afs_dir_search_bucket()`, `afs_dir_search()`. `iter->loop_check` is the corruption guard for hash-chain traversal.
- **Dependencies/integration:** Reads the same directory blob edited by `dir_edit.c` and loaded/validated by `dir.c`. Uses `validate_lock` ownership conventions from `afs_read_dir()` and returns directory version info used by lookup/revalidation logic.
- **Risks/study notes:** Hash-chain corruption, bad block lookup, or unexpected loops degrade to `-ESTALE` and directory invalidation. This file is small but central: it is the fast path that makes `afs_do_lookup()` prefer hash-table search before optional linear lookup-ahead/bulk-status fetches.
