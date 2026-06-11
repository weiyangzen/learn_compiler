# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/trampoline_count.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/trampoline_count.c`
- Purpose: verifies the kernel-enforced maximum number of trampoline links and the error code for one-extra attachment.
- Important symbols: `load_prog()`, `test_trampoline_count()`, `get_bpf_max_tramp_links()`, expected `-E2BIG`.
- Dependencies: raw object loading from `test_trampoline_count.bpf.o`, generic `bpf_program__attach()`, and module trigger `trigger_module_test_read()`.
- Integration role: coverage for trampoline link capacity accounting.
- Risks: none beyond depending on correct kernel limit reporting.
- Study notes: the test intentionally loads many separate objects so each attachment consumes a distinct trampoline slot.
