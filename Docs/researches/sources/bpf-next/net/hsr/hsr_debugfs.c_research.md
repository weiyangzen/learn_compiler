# Research: sources/bpf-next/net/hsr/hsr_debugfs.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/hsr/hsr_debugfs.c`
- Purpose: debugfs exposure for HSR/PRP node tables.
- Important symbols: `hsr_node_table_show()`, `hsr_debugfs_init()`, `hsr_debugfs_term()`, root helpers, and `hsr_debugfs_rename()`.
- Dependencies/integration: reads `struct hsr_priv` and node database under RCU; creates per-device `node_table` files beneath a global `hsr` debugfs root.
- Risks/study notes: purely diagnostic. Output differs for PRP vs HSR. Debugfs creation failures are logged but otherwise nonfatal, so runtime behavior should not depend on this path.
