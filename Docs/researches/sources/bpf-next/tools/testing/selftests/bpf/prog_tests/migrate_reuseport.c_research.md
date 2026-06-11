# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/migrate_reuseport.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/migrate_reuseport.c`
- Purpose: comprehensive reuseport child-socket migration test matrix across IPv4/IPv6 and multiple TCP request states (`ESTABLISHED`, `SYN_RECV`, `NEW_SYN_RECV`).
- Important symbols/config: `test_cases[]` encode family/state/drop-ack/fastopen/timer-expiry variants; `start_servers()` creates a 5-socket reuseport group and attaches `migrate_reuseport` BPF; `update_maps()` populates `reuseport_map` and `migrate_map`; `migrate_dance()` forces listener shutdown/relisten to move queued requests; `count_requests()` verifies all `NR_CLIENTS` are accepted and BPF counters match.
- Dependencies/integration: uses `test_migrate_reuseport.skel.h`, XDP attach on loopback to drop ACKs, `TCP_FASTOPEN`, epoll, and live client/server traffic.
- Risks/study notes: one of the most stateful tests in the set; many branches depend on Linux TCP internal migration points. The comments are the main roadmap for understanding the scenario choreography.
