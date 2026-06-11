# Research: sources/bpf-next/kernel/audit_tree.c

Source group: `group-003897-e4dd596e4a79`
Grouped report: `Docs/researches/groups/group-003897-e4dd596e4a79_research.md`

## `sources/bpf-next/kernel/audit_tree.c`
- Purpose: recursive directory tree audit tagging using fsnotify marks and chunked inode ownership structures, with deferred pruning when watched roots disappear.
- Important symbols/config: `struct audit_tree` models a watched tree root/path and linked rules; `struct audit_chunk` ties an inode/mark to one or more owning trees; `struct audit_tree_mark` wraps the fsnotify mark. Core flows are `audit_make_tree()`, `audit_add_tree_rule()`, `audit_remove_tree_rule()`, `audit_tree_lookup()`, `audit_trim_trees()`, `audit_tag_tree()`, and prune helpers (`prune_thread`, `evict_chunk()`, `prune_one()`).
- Dependencies: fsnotify, path/mount traversal (`collect_paths`, `path_is_under`), refcounting/RCU, audit filter mutex, kernel thread pruning, and hash-based lookup keyed by inode fsnotify-mark address.
- Integration role: used by audit rule code for `AUDIT_DIR`-style subtree matching and by runtime inode filtering paths through `audit_tree_lookup()` and `audit_tree_match()`.
- Risks: this is heavily concurrency-sensitive. It combines RCU readers, `hash_lock`, fsnotify group locking, rule lists, and delayed pruning; incorrect ordering would corrupt tree/chunk ownership. The high-bit tagging in `owners[].index` is compact but subtle. Cleanup paths intentionally split “tagged” vs “untagged” chunks.
- Study notes: start with the comment block on list/refcount relationships; it is essential. Then trace add/remove: rule creation builds `audit_tree`, tags mount path chunks, later fsnotify mark freeing triggers `evict_chunk()` and rule removal/pruning.
