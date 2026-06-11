# Research: sources/bpf-next/fs/ocfs2/heartbeat.c

Source group: `group-003643-4aa65ffcfd6e`
Grouped report: `Docs/researches/groups/group-003643-4aa65ffcfd6e_research.md`

## `sources/bpf-next/fs/ocfs2/heartbeat.c`
- Purpose: minimal node-heartbeat bookkeeping for cluster membership and recovery triggering.
- Important symbols/configuration: `ocfs2_init_node_maps()` initializes `osb->node_map_lock` and the recovering-orphan-dir bitmap. `ocfs2_do_node_down()` is the cluster callback that starts recovery with `ocfs2_recovery_thread()`. Bit operations are wrapped by `ocfs2_node_map_set_bit/clear_bit/test_bit`.
- Dependencies: uses Linux bitmap helpers and OCFS2 recovery/journal infrastructure through `ocfs2_recovery_thread()` and `ocfs2_super`.
- Integration role: provides the local node-map primitives and the cluster “node down” entry point used by DLM/cluster connection setup in `dlmglue.c`.
- Risks and study notes: behavior is intentionally small but important. `ocfs2_do_node_down()` explicitly ignores notifications before `osb->cconn` is ready, relying on later slot checks; that deferred handling is a correctness assumption worth keeping in mind when studying mount-time recovery windows.
