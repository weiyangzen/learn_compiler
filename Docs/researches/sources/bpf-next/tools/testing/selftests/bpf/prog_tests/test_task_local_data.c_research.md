# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_task_local_data.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_task_local_data.c`
- Purpose: validates the userspace task-local-data library and BPF visibility of task-local storage under normal use, key-creation races, and constrained dynamic-size configurations.
- Key symbols: `TLD_DEFINE_KEY(value0_key, ...)`, `reset_tld()`, global `tld_keys`, thread worker functions, and BPF-visible `bss->test_value*`.
- Execution path: basic test creates static/dynamic keys, enforces size/count limits, and uses 32 threads to write/read thread-specific values while serializing BPF program runs with `global_mutex`. Race test repeatedly spawns threads racing `tld_create_key()`, then checks no data overlap and successful BPF reads. Dynamic-size test creates as many int slots as allowed, verifies overflow yields `-E2BIG`, and confirms BPF can still read the static key.
- Dependencies/integration: includes `task_local_data.h` directly with compile-time configuration macros, plus a skeleton whose `task_main` program reads TLD values from `tld_data_map`.
- Risks/study notes: this file exercises both library metadata management and BPF integration; direct manipulation of `tld_meta_p` is explicitly test-only and not normal API usage.
