# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pkt_access.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pkt_access.c`
- Purpose: tests a TC classifier BPF object against canned IPv4 and IPv6 packets using `BPF_PROG_TEST_RUN`.
- Key symbols/config: loads `./test_pkt_access.bpf.o` as `BPF_PROG_TYPE_SCHED_CLS`; `bpf_test_run_opts.repeat = 100000`; feeds `pkt_v4` then `pkt_v6` and checks `topts.retval`.
- Dependencies/integration: `network_helpers.h` packet fixtures and generic test-run helpers rather than skeletons.
- Risks/study notes: purely functional black-box test; high repeat count also exercises runtime path and JIT/interpreter stability.
