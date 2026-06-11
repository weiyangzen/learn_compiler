# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fexit_stress.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fexit_stress.c`
- Purpose: serial stress test for maximum fexit trampoline links. It queries `get_bpf_max_tramp_links()`, loads that many tiny tracing programs attached to `bpf_fentry_test1`, creates links for each, and ensures at least one test run succeeds.
- Dependencies/integration: uses `libbpf_find_vmlinux_btf_id()`, raw `bpf_prog_load()`, `bpf_link_create()`, and `bpf_prog_test_run_opts()`. Risks/study notes: resource-heavy and deliberately serial; main value is exercising link-limit handling.
