# Research: sources/bpf-next/fs/ocfs2/cluster/nodemanager.c

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/cluster/nodemanager.c`
Top-level cluster configuration and lifecycle module: configfs cluster/node objects, node lookup by number/IP, local-node designation, transport startup/shutdown, heartbeat subsystem startup, and sysfs registration. Important symbols are the global `o2nm_single_cluster`, `struct o2nm_cluster` configfs operations, node attribute stores, `o2nm_get_node_by_*()`, `o2nm_depend_*()` helpers, and `init_o2nm()/exit_o2nm()`. It integrates heartbeat, transport, quorum-facing configuration, and configfs default groups (`node`, `heartbeat`); risks include singleton-global assumptions, configfs lifetime rules, partial attribute initialization before node activation, and side effects when toggling the local node. Study notes: read it as the cluster control plane rather than data path code.
