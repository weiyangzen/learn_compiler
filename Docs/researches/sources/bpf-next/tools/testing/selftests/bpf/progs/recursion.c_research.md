# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/recursion.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/recursion.c`
Purpose: test map-operation recursion handling through fentry on `htab_map_delete_elem`. `on_delete()` increments `pass1` for `hash1`, increments `pass2` for `hash2`, and recursively deletes from `hash2` again. Study note: the file is intentionally tiny because the interesting behavior is re-entrant helper execution.
