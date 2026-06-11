# Research: sources/bpf-next/fs/ocfs2/cluster/heartbeat.h

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/cluster/heartbeat.h`
Public heartbeat API and constants for timeout policy, region naming, and callback registration. Important definitions are `O2HB_REGION_TIMEOUT_MS`, `O2HB_LIVE_THRESHOLD`, `o2hb_dead_threshold`, `struct o2hb_callback_func`, and exported helpers for callback registration, live-node map queries, and global-heartbeat detection. It is the contract used by quorum, nodemanager, networking, and filesystem clustering code; risk is that several behaviors depend on global mutable state rather than explicit context. Study notes: this header tells you which heartbeat services are intended for cross-subsystem use versus kept local in `heartbeat.c`.
