# Research: sources/bpf-next/tools/testing/selftests/drivers/net/team/non_ether_header_ops.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/team/non_ether_header_ops.sh`
Purpose: reproduces a crash scenario involving inherited `header_ops` across `gre -> bond -> team` stacking and IPv6 MLD-triggered L2 header generation. Important symbols: namespace setup, `g0` GRE over dummy-backed local address, `b0` bond, `t0` team; repeated `ping -6 -I t0 ff02::1` stimulates the problematic path. Dependencies: `net/lib.sh` for namespace management and cleanup. Integration role: pure regression reproducer for a previously crashing non-Ethernet stacking case. Risks/study notes: there are no explicit assertions beyond “did not crash”; success is survival.
