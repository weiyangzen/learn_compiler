# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_bypass_prot_mem.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_bypass_prot_mem.c`
- Purpose: tests socket protocol-memory bypass behavior under sysctl and BPF cgroup control for TCP/UDP over IPv4/IPv6.
- Key symbols/config: `test_case` abstracts socket creation and memory accounting; `check_bypass()` creates two sockets, sends enough data to allocate at least `NR_PAGES`, samples protocol memory counters before/after via BPF-collected `*_memory_allocated`, and expects growth only when bypass is disabled. `run_test()` toggles `/proc/sys/net/core/bypass_prot_mem` and later attaches cgroup program `sock_create`.
- Dependencies/integration: `sk_bypass_prot_mem.skel.h`, `network_helpers.h`, cgroup helpers, netns helpers (`make_netns/open_netns/remove_netns`), sysctl writes.
- Risks/study notes: host-memory/accounting behavior is kernel-dependent and asynchronous, especially for UDP receive queues; the test explicitly drains UDP queues to stabilize accounting.
