# Research: sources/bpf-next/fs/ocfs2/heartbeat.h

Source group: `group-003643-4aa65ffcfd6e`
Grouped report: `Docs/researches/groups/group-003643-4aa65ffcfd6e_research.md`

## `sources/bpf-next/fs/ocfs2/heartbeat.h`
- Purpose: declarations for heartbeat/node-map helpers.
- Important symbols/configuration: exports node-map init, node-down callback, and bit set/clear/test helpers.
- Dependencies: depends on `struct ocfs2_super` and `struct ocfs2_node_map` from wider OCFS2 headers.
- Integration role: lightweight API used by cluster/recovery code to track live and recovering nodes.
- Risks and study notes: no logic here; semantics come from `heartbeat.c` and from how callers interpret each bitmap.
