# Research: sources/bpf-next/tools/testing/shared/maple-shared.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/shared/maple-shared.h`
Purpose: common config/header layer for maple-tree shared tests. Important symbols/config: `CONFIG_DEBUG_MAPLE_TREE`, `CONFIG_MAPLE_SEARCH`, `MAPLE_32BIT`, inclusion of `shared.h`, `linux/init.h`, and `kfree_rcu` macro wired to `maple_rcu_cb`. Dependencies/integration: consumed by `maple-shim.c` and VMA tests that import maple tree code. Risks/study notes: hard-enables debug/search features, so behavior may differ from production configs.
