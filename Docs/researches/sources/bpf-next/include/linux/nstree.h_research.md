# Research: sources/bpf-next/include/linux/nstree.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/nstree.h`
- Purpose: declares namespace-tree operations layered over `struct ns_tree`/`ns_common`.
- Important symbols/config: global roots for each namespace type, node/root init/add/delete helpers, `to_ns_tree()` `_Generic` mapper, `ns_tree_gen_id()`, lookup and adjacency helpers, and convenience macros `ns_tree_add[_raw]`, `ns_tree_remove`, `ns_tree_active`.
- Dependencies/integration: depends on `nstree_types.h`, `nsproxy.h`, `rbtree`, `rculist`, `cookie.h`, nsfs uapi; this is the API for maintaining the unified/per-type namespace indices described in the namespace headers.
- Risks/study notes: ID assignment and tree insertion are split (`__ns_tree_gen_id` vs `__ns_tree_add_raw`), so callers must use the right helper; `ns_tree_active()` checks RB node emptiness, not active refcount.
