# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cpu_mask.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cpu_mask.c`
- Purpose: parser unit test for `parse_cpu_mask_str()` from libbpf internals. `validate_mask()` checks parsed boolean arrays against expected bit strings across valid and invalid mask strings.
- Dependencies/integration: includes `bpf/libbpf_internal.h` for the parser and only uses local user-space assertions. Risks/study notes: pure userspace test, good for understanding supported CPU mask grammar and rejection cases.
