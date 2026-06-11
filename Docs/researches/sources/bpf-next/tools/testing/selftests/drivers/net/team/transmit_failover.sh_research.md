# Research: sources/bpf-next/tools/testing/selftests/drivers/net/team/transmit_failover.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/team/transmit_failover.sh`
Purpose: checks basic transmit failover via the `enabled` team option across broadcast, round-robin, and random modes without `teamd`. Important symbols: `environment_create()` builds dual-link topology; `team_test_mode_failover()` toggles `enabled` on `eth1`, waits for `teamnl` state convergence, and validates which member receives traffic. Dependencies: `team_lib.sh`, `teamnl`, `iperf3`, `tcpdump`. Integration role: direct in-kernel team option behavior test for simple modes. Risks/study notes: intentionally excludes `activebackup` and `loadbalance` because `enabled` alone does not model their behavior.
