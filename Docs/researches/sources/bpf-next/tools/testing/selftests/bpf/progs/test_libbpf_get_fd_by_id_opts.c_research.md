# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_libbpf_get_fd_by_id_opts.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_libbpf_get_fd_by_id_opts.c`
Sleepable LSM program on `bpf_map` used to test access checks around libbpf `*_get_fd_by_id_opts()` flows. It compares the incoming `map` pointer against the BPF-side `data_input` map object and rejects write-mode opens (`FMODE_WRITE`) with `-EACCES`. The key study note is that it relies on direct map-object identity in the hook context.
