# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sleepable_tracepoints.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sleepable_tracepoints.c`
- Purpose: validates sleepable tracepoint/raw-tracepoint/tp_btf program attachment and test-run behavior, including rejection cases.
- Important symbols/configuration: `run_test()` triggers `getcwd` via raw syscall and checks BSS flags; separate helpers cover auto-attach, attach-only success, expected attach rejection, bare raw tracepoint/tracepoint APIs, and `bpf_prog_test_run_opts()`.
- Dependencies: `test_sleepable_tracepoints.skel.h`, `test_sleepable_tracepoints_fail.skel.h`, libbpf attach APIs, and `__NR_getcwd`.
- Integration role: confirms both supported attach surfaces and unsupported combinations for sleepable tracepoint programs.
- Risks: attachment semantics are kernel-version sensitive; the file mixes runtime-triggered tests with verifier/load rejection tests.
- Study notes: `test_run_on_cpu_reject` is notable because it asserts a specific flag combination is forbidden for these programs.
