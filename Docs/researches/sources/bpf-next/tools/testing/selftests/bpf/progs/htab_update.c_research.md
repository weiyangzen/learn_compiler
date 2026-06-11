# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/htab_update.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/htab_update.c`
Purpose: regression test for updating a hash map whose value contains a BTF-managed field (`bpf_timer`) during object field freeing. Important symbols are `struct val`, map `htab`, globals `pid`, `update_err`, and `bpf_obj_free_fields()` fentry hook performing `bpf_map_update_elem()`; integration is around safe map-value replacement semantics for managed fields.
