# Research: sources/bpf-next/drivers/of/dynamic.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/of/dynamic.c`
Runtime mutation layer for live device trees. It implements node refcounting (`of_node_get()`/`put()`), reconfiguration notifiers, attach/detach primitives, dynamic property/node duplication, and the full changeset engine (`of_changeset_*`) for apply/revert with notifier emission and partial rollback attempts. Risks/study notes: the code explicitly warns that failed apply/revert sequences can leave live-tree state uncertain, overlay nodes have extra refcount/leak diagnostics, and successful mutation depends on careful interaction between `of_mutex`, `devtree_lock`, sysfs attachment, and notifier side effects.
