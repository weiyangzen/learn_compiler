# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/section_names.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/section_names.c`
- Purpose: table-driven validation of libbpf section-name to program-type/attach-type mapping.
- Key symbols/config: `struct sec_name_test tests[]` enumerates accepted and rejected section names; `test_prog_type_by_name()` calls `libbpf_prog_type_by_name()`, `test_attach_type_by_name()` calls `libbpf_attach_type_by_name()`.
- Dependencies/integration: pure libbpf parser behavior, no BPF object loading required.
- Risks/study notes: static compatibility matrix; useful as a compact reference for legacy and current section naming conventions.
