# Research: sources/bcc/tests/cc/test_cg_storage.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_cg_storage.cc`
- Purpose: validates cgroup-local storage and percpu cgroup-local storage map wrappers can load and that unattached maps reject direct host-side access.
- Important symbols/config: inline BPF uses `BPF_CGROUP_STORAGE` / `BPF_PERCPU_CGROUP_STORAGE`; host uses `get_cg_storage_table` and `get_percpu_cg_storage_table`.
- Dependencies: kernel guards `>=4.19` and `>=4.20`, `BPF.h`, Catch2.
- Integration role: checks map declaration support and expected runtime model: storage exists only after program attachment to a cgroup hook.
- Risks/study notes: negative-path-focused; it does not verify successful storage access under real attachment.
