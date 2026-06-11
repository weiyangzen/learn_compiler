# Research: sources/binutils-gdb/libctf/testsuite/libctf-lookup/add-to-opened.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/add-to-opened.c`
- Test driver for modifying a `ctf_open()`ed dict: verifies that edits to existing readonly types fail with `ECTF_RDONLY`, while adding genuinely new dynamic types succeeds and survives rewrite.
- Exercises `ctf_open`, `ctf_dict_open`, many `ctf_add_*` APIs, `ctf_set_array`, `ctf_write_mem`, and `ctf_type_reference`. Risk/study: this is a regression guard around mixed readonly/dynamic state, especially reserialization of opened dicts.
