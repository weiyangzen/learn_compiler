# Research: sources/bpf-next/drivers/firewire/core-topology.c

Source group: `group-001286-e784f6af298b`
Grouped report: `Docs/researches/groups/group-001286-e784f6af298b_research.md`

## `sources/bpf-next/drivers/firewire/core-topology.c`
- Purpose: parses self-ID packets after bus reset, builds/updates the in-memory bus topology tree, computes hop/gap metadata, and emits node lifecycle events.
- Important symbols: `fw_node_create()`, `build_tree()`, `update_tree()`, `fw_destroy_nodes()`, `fw_core_handle_bus_reset()`, plus helpers `update_hop_count()` and `update_topology_map()`.
- Dependencies: self-ID decoding helpers from `phy-packet-definitions.h`, node/device event handling through `fw_node_event()`, card state from `core.h`, and tracepoints.
- Integration role: this is the topology engine between low-level bus-reset notifications from controller drivers and higher-level device/card policy. It updates `card->root_node`, `irm_node`, `local_node`, gap count status, and the exposed topology map CSR image.
- Algorithm notes: `build_tree()` consumes self-ID sequences bottom-up using a stack of child subtrees, abuses `node->color` temporarily to remember the parent-port index, then fixes backlinks when the parent node is processed. `update_tree()` compares old and new trees port-by-port to emit found/lost/updated/link/reset events incrementally.
- Risks: correctness is tightly coupled to self-ID parsing assumptions. Invalid parent counts, stack underflow, or mismatched PHY IDs abort topology construction. On failure, code logs and leaves a FIXME for forced bus reset recovery.
- Study notes: `gap_count` becomes `GAP_COUNT_MISMATCHED` if nodes disagree, intentionally forcing later bus-manager reconfiguration. `beta_repeaters_present` is derived from `SCODE_BETA` nodes with more than one connected port and feeds gap-count policy in `core-card.c`.
