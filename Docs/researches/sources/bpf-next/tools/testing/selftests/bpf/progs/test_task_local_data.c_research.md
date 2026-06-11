# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_task_local_data.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_task_local_data.c`
- Purpose/integration: syscall program validating access to task-local data through helper wrappers from `task_local_data.bpf.h`.
- Key symbols/deps/risks: local `struct tld_object`, `tld_object_init()`, `tld_get_data()`, and globals `test_value0/1/2`. It checks three present keys and one missing key, returning distinct status codes; behavior depends entirely on the helper/header contract visible by name, not reimplemented here.
