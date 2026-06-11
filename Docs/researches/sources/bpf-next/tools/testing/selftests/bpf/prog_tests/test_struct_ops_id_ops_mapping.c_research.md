# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_id_ops_mapping.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_id_ops_mapping.c`
- Purpose: checks struct_ops ID to ops mapping across two independently loaded struct_ops instances.
- Key symbols: `bpf_map_get_info_by_fd()` populates `bpf_map_info.id`; each skeleton stores the other's or its own map ID into `bss->st_ops_id`; `syscall_prog` and tracing path both exercise `.test_1`.
- Execution path: loads two skeletons, captures each `st_ops_map` ID, writes IDs into corresponding BSS, attaches both, triggers trace path via `sys_gettid()`, then runs each syscall program via `bpf_prog_test_run_opts()` and expects `test_err == 0`.
- Dependencies/integration: depends on paired skeletons whose BPF side understands `st_ops_id` and mapping logic.
- Risks/study notes: this is an inter-object identity test; success depends on kernel map IDs being surfaced consistently through BPF-side lookup logic.
