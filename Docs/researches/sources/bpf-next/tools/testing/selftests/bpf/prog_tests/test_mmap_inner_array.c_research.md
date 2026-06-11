# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_mmap_inner_array.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_mmap_inner_array.c`
- Purpose: checks that an inner array map can be mmapped and updated indirectly through an outer map association observed by BPF.
- Key symbols: `inner_array_fd`, `outer_map`, `bss->{pid,pid_match,outer_map_match,done}`, and `data->match_value`.
- Execution path: opens/loads the skeleton, mmaps one page of `inner_array`, attaches programs, sets current PID in BSS, waits briefly, confirms no outer-map match and `*val == 0`, then inserts `inner_array_fd` into `outer_map` keyed by PID and expects BPF to mark done and write `match_value` into the mmapped page.
- Dependencies/integration: depends on mmap-able BPF array-map support and libbpf `bpf_map__update_elem()`.
- Risks/study notes: synchronization is via `usleep(1)`, so timing assumptions are minimal but still implicit; validates both control-plane wiring and data-plane shared mapping.
