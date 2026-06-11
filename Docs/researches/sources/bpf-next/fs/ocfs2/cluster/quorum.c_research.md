# Research: sources/bpf-next/fs/ocfs2/cluster/quorum.c

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/cluster/quorum.c`
Implements quorum/fencing policy based on the intersection of heartbeating nodes and connected nodes, with delayed decisions while node state is in transition. Important symbols are `struct o2quo_state`, the event hooks `o2quo_hb_*()` / `o2quo_conn_*()`, `o2quo_make_decision()`, and `o2quo_fence_self()` which escalates to panic or reboot according to cluster policy. It integrates with heartbeat callbacks and transport connection events, using holds to avoid premature fencing during races; risk is obvious high blast radius, plus subtle correctness dependence on event ordering and accurate maintenance of the heartbeat/connection bitmaps. Study notes: understand the odd-node and even-node quorum branches separately.
