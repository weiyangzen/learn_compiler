# Research: sources/bpf-next/drivers/net/bonding/bond_debugfs.c

Source group: `group-002352-e3f0a5864e5e`
Grouped report: `Docs/researches/groups/group-002352-e3f0a5864e5e_research.md`

## `sources/bpf-next/drivers/net/bonding/bond_debugfs.c`
- Purpose: optional debugfs exposure for bonding internals, currently focused on showing the ALB receive-load-balancing hash table.
- Important symbols/config: under `CONFIG_DEBUG_FS && !CONFIG_NET_NS`, `bond_debug_rlb_hash_show()` prints `ip_src`, `ip_dst`, destination MAC, and assigned slave from `BOND_ALB_INFO(bond).rx_hashtbl`; `bond_debug_register/unregister/reregister()` manage per-bond directories below a global `bonding` root.
- Dependencies/integration: depends on debugfs, seq_file, bonding core types, and ALB data structures; outside the config guard the same symbols compile to no-op stubs, preserving call sites.
- Risks/study notes: debugfs support is intentionally disabled when network namespaces are enabled, which is a notable visibility gap; table dump holds `bond->mode_lock` while iterating, so it reflects a consistent snapshot but can still only show ALB mode state.
