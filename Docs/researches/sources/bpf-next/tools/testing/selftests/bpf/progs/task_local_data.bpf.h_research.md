# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/task_local_data.bpf.h

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/task_local_data.bpf.h`
Header-only library for task-local data (TLD) keyed by names and cached offsets. Important pieces are `tld_data_map`, `tld_key_map`, `tld_object_init()`, `__tld_fetch_key()`, and macro `tld_get_data(...)`; the design depends on developer-provided `struct tld_keys`, task storage, and page-sized packed metadata/data layouts, with main risks around offset caching, constant-size assumptions, and BTF generation tricks.
