# Research: sources/bpf-next/fs/ocfs2/cluster/netdebug.c

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/cluster/netdebug.c`
`CONFIG_DEBUG_FS`-gated debugfs views for network send tracking, socket containers, connection stats, and connected-node bitmaps. Key symbols are the debug lists `sock_containers` / `send_tracking`, the add/remove hooks `o2net_debug_add_*()`, seq-file iterators, and the file operations for `o2net` debug entries. It integrates with the TCP subsystem’s internal structures and uses a dummy list-entry technique to iterate safely under spinlock; risks are debug-only but nontrivial, especially list iteration tricks, dependence on internal struct invariants (`st_task`, `sc_page`), and lock ordering with BH-disabled spinlocks. Study notes: useful mainly to infer what the transport layer considers important runtime state.
