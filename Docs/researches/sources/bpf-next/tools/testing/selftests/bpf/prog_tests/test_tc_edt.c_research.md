# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_tc_edt.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_tc_edt.c`
- Purpose: end-to-end traffic-shaping test verifying a TC BPF EDT program enforces an approximate target throughput over a veth pair in separate namespaces.
- Key symbols: namespace names, fixed IPv4 addresses, `TARGET_RATE_MBPS`, `TX_BYTES_COUNT`, `RATE_ERROR_PERCENT`, `setup()`, `run_test()`.
- Execution path: creates client/server namespaces and veths, configures `fq` qdisc on server side, attaches `tc_prog` to `veth2`, writes `target_rate` into BSS, transfers 1 MB over TCP, times the transfer with `get_time_ns()`, and asserts measured rate is within 2% of target.
- Dependencies/integration: uses `network_helpers.h` for namespace, server, connection, and send/recv orchestration; depends on `tc`/`ip` tooling and BPF TC program support.
- Risks/study notes: performance thresholds can be noisy in loaded environments; cleanup is manual namespace removal and happens only after `run_test()`.
