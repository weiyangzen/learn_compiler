# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_lookup_key.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_lookup_key.c`
Sleepable LSM program testing key lookup ksyms: `bpf_lookup_user_key`, `bpf_lookup_system_key`, and `bpf_key_put`. It chooses user or system lookup based on `key_serial`, filters by `monitored_pid`, and returns `-ENOENT` when lookup fails. Integration-wise it validates BPF keyring interfaces and release discipline.
