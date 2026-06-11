# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockopt_inherit.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockopt_inherit.c`
- Purpose: tests custom sockopt inheritance semantics across listener, accepted child, and connecting client sockets under cgroup sockopt BPF hooks.
- Important symbols: custom optnames `CUSTOM_INHERIT1/2` and `CUSTOM_LISTENER`; `server_thread()` checks values before and after `accept()`; `custom_cb()` seeds custom sockopts on socket creation.
- Dependencies: `sockopt_inherit.skel.h`, `cgroup_helpers.h`, `network_helpers.h`, pthread condition variables for server startup synchronization.
- Integration role: attaches both getsockopt and setsockopt BPF programs to a cgroup, then drives a loopback client/server exchange using helper APIs that invoke `custom_cb`.
- Risks/study notes: correctness depends on custom level `SOL_CUSTOM` being fully handled by the BPF side; server/client synchronization is explicit but minimal; printed diagnostics come from `verify_sockopt()` rather than selftest-only assertions.
