# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_perf.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_perf.c`
- Purpose: simple throughput-oriented test-run benchmark for a dummy XDP program.
- Important symbols/config: loads `xdp_dummy.bpf.o`, runs it 1,000,000 times over 128-byte buffers via `bpf_prog_test_run_opts()`, and asserts pass-through behavior.
- Dependencies/integration: uses only standard test-run/object-load APIs.
- Risks/study notes: there is no explicit timing assertion in the visible code; it is more a stress/smoke run than a pass/fail performance threshold.
