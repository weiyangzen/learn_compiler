# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_storage_tracing.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_storage_tracing.c`
- Purpose: tests tracing programs that attach socket local storage and observe TCP lifecycle state transitions.
- Important symbols/configuration: `struct sk_stg` stores `pid`, `last_notclose_state`, and `comm`; `check_sk_stg()` validates map contents per socket; `do_test()` drives a loopback TCP connection through shutdown paths and checks expected TCP states.
- Dependencies: `test_sk_storage_tracing.skel.h`, `test_sk_storage_trace_itself.skel.h`, `network_helpers.h`, socket syscalls, and a BPF map keyed by socket FD.
- Integration role: proves tracing programs can populate per-socket storage for listen, active, and passive sockets and that self-tracing is rejected (`test_sk_storage_trace_itself__open_and_load()` must return `NULL`).
- Risks: state assertions rely on exact kernel TCP state progression (`BPF_TCP_FIN_WAIT2`, `BPF_TCP_LAST_ACK`), so kernel behavior changes could break expectations.
- Study notes: `del_sk_stg_map` is used as a control signal to trigger deletion behavior; the deliberate self-tracing load failure is an important verifier/attachment guardrail test.
