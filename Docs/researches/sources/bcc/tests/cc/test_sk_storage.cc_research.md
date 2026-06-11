# Research: sources/bcc/tests/cc/test_sk_storage.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_sk_storage.cc`
- Purpose: tests host-side access to `BPF_SK_STORAGE` maps keyed by socket FD.
- Important symbols/config: BPF program calls `sk_storage_get(..., BPF_SK_STORAGE_GET_F_CREATE)`; host uses `get_sk_storage_table<unsigned long long>()`, `get_value`, `update_value`, `remove_value`.
- Dependencies: kernel `>=5.2`, UDP socket creation, `BPF_PROG_TYPE_CGROUP_SKB`.
- Integration role: validates `sk_storage` declaration support, program-load compatibility, and CRUD semantics from userspace.
- Risks/study notes: the loaded program is not attached, so program-side increment path is not exercised; only map API semantics are.
