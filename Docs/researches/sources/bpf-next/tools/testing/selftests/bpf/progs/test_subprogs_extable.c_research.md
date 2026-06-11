# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_subprogs_extable.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_subprogs_extable.c`
- Purpose/integration: fexit programs for exception-table/subprog coverage when dereferencing a returned pointer and calling `bpf_for_each_map_elem()`.
- Key symbols/deps/risks: `test_array`, `triggered`, callback `test_cb`, and three nearly identical `handle_fexit_ret_subprogs*` programs. Direct volatile dereferences of `ret` and `ret->f_mode` are intentional faultable accesses for extable handling tests.
