# Research: sources/bpf-next/fs/ocfs2/cluster/heartbeat.c

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/cluster/heartbeat.c`
Large implementation of disk heartbeat regions: configfs-managed regions, per-region kthreads, slot read/write BIOs, membership detection, timeout negotiation, pinning, debugfs, and callback dispatch for node up/down events. Important symbols include `struct o2hb_region`, `struct o2hb_disk_slot`, `o2hb_thread()`, `o2hb_do_disk_heartbeat()`, `o2hb_check_slot()`, timeout handlers, configfs attribute stores, and callback registration/pinning helpers. Dependencies span block I/O, nodemanager, TCP messaging, quorum, configfs/debugfs, and global/shared heartbeat mode state; risks are extensive concurrency and lifetime coupling among `o2hb_live_lock`, `o2hb_callback_sem`, kthread shutdown, configfs item lifetime, timeout negotiation, and quorum-region bookkeeping. Study notes: break it into four subsystems first: slot I/O, membership state machine, configfs region lifecycle, and callback/pinning policy.
