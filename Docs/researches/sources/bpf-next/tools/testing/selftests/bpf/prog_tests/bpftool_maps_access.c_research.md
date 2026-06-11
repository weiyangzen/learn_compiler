# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpftool_maps_access.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpftool_maps_access.c`
- Purpose: exercises bpftool’s ability to read, write, delete, iterate, and create nested maps under a BPF LSM/security policy that protects selected maps.
- Important symbols: `general_setup()`, `test_basic_access()`, helpers that format bpftool commands (`lookup_map_value()`, `write_map_value()`, `iterate_on_map_values()`, `create_inner_map()`, `create_outer_map()`), and `tests[]`.
- Dependencies/config: requires bpftool command helpers, a loaded `security_bpf_map` skeleton enforcing access control, bpffs pin dir creation, and external `bpf_iter_map_elem.bpf.o` for iterator pinning.
- Integration role: validates command-line access paths by both map name and pinned path, under protected vs unprotected policy, and checks nested `hash_of_maps` creation/update flows.
- Risks/study notes: assertions invert bpftool exit-code expectations for protected writes/deletes through `write_must_fail`. This is an integration test spanning BPF policy, bpftool CLI, and bpffs state.
