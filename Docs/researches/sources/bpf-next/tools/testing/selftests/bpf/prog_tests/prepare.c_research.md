# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/prepare.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/prepare.c`
- Purpose: tests libbpf `bpf_object__prepare()` semantics both before load and through a later full load/test-run path.
- Key symbols/config: `check_prepared()` treats map FDs as the preparedness signal; `test_prepare_no_load()` checks `prepare()` alone, `test_prepare_load()` follows with `prepare__load()` and a packet test run against `skel->progs.program`.
- Dependencies/integration: `prepare.skel.h`, `network_helpers.h`, `bpf_test_run_opts`, and libbpf object state management.
- Risks/study notes: the core observable is map FD allocation before program load; useful for understanding new libbpf object lifecycle stages rather than BPF logic itself.
