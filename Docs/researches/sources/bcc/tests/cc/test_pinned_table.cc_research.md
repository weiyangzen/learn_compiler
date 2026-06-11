# Research: sources/bcc/tests/cc/test_pinned_table.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_pinned_table.cc`
- Purpose: exercises pinned-map support through bpffs for normal hash maps and socket storage maps.
- Important symbols/config: uses `BPF_TABLE_PINNED(...)`, `bpf_obj_pin(...)`, manual `/sys/fs/bpf` mount management, and `BPF_F_NO_PREALLOC`.
- Dependencies: kernel guards `>=4.12` and `>=5.2`, privileged mount/unmount operations, `BPF.h`, Catch2.
- Integration role: validates that pinned maps can be reopened by later BPF programs and that pinned `sk_storage` maps expose helper methods such as `.sk_storage_get()`.
- Risks/study notes: mutates global bpffs state and assumes no conflicting mount/path ownership; cleanup is manual and failure-prone if interrupted.
