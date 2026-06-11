# Research: sources/bpf-next/fs/ocfs2/cluster/nodemanager.h

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/cluster/nodemanager.h`
Defines the in-kernel cluster/node data structures and exported lookup/dependency APIs. Important symbols are `struct o2nm_node`, `struct o2nm_cluster`, the fence-mode enum, `o2nm_single_cluster`, and the lookup/depend helpers. It is the shared state model used by heartbeat, quorum, and networking; risk is that many users rely on the singleton cluster and direct field semantics, so structure changes are high-impact. Study notes: pair it with `ocfs2_nodemanager.h` to separate internal state from user/kernel ABI constants.
