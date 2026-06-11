# Research: sources/bpf-next/tools/testing/shared/maple-shim.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/shared/maple-shim.c`
Purpose: compiles kernel `lib/maple_tree.c` into the userspace harness and supplies the RCU free callback. Important symbols: inclusion of `../../../lib/maple_tree.c`, `maple_rcu_cb()` freeing `struct maple_node` via `maple_node_cache`. Dependencies/integration: depends on `maple-shared.h`, slab shim APIs, and maple node layout. Risks/study notes: correct `container_of(head, struct maple_node, rcu)` mapping is essential for RCU-backed frees.
