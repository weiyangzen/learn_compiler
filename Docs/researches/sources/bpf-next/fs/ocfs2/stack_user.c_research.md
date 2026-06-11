# Research: sources/bpf-next/fs/ocfs2/stack_user.c

Source group: `group-003647-08aa17123e39`
Grouped report: `Docs/researches/groups/group-003647-08aa17123e39_research.md`

## `sources/bpf-next/fs/ocfs2/stack_user.c`
- Purpose: implements the `"user"` OCFS2 cluster stack plugin, bridging OCFS2 to `fs/dlm` plus a userspace control daemon via `/dev/ocfs2_control`.
- Control protocol: handshake states (`INVALID/READ/PROTOCOL/VALID`), fixed protocol tag `T01\n`, then text commands `SETN`, `SETV`, and `DOWN`. `ocfs2_control_install_private()` commits per-file handshake state into global node/protocol state only when both node and version are present.
- Important symbols: `struct ocfs2_live_connection` tracks per-mount lockspace/runtime state; `struct ocfs2_control_private` stores per-open handshake progress; `running_proto`, `ocfs2_control_this_node`, and `ocfs2_control_opened` are global coordination points.
- DLM integration: `user_dlm_lock/unlock`, `user_plock`, AST wrappers, and version negotiation via a dedicated `VERSION_LOCK` LVB. `get_protocol_version()` uses EX->PR conversion or PR readback to converge all nodes on a compatible protocol.
- Recovery/integration role: `ocfs2_ls_ops` wires DLM recovery callbacks into OCFS2 recovery handling, and `user_cluster_connect()` decides between `WITH_CONTROLD` and `NO_CONTROLD` modes based on `dlm_new_lockspace()` results.
- Risks: global singleton control state means all mounts share one negotiated node/protocol; valid daemon close with active connections triggers `emergency_restart()`; several waits (`wait_for_completion`, `wait_event`) have no timeout; protocol parsing is strict fixed-length text and rejects any framing deviation.
