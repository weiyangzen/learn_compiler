# Research: sources/bpf-next/tools/testing/selftests/drivers/net/team/decoupled_enablement.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/team/decoupled_enablement.sh`
Purpose: verifies independent `tx_enabled` and `rx_enabled` team port behavior with a single-member topology. Important symbols/config: IPv4/IPv6 mode switch via `-4`; `environment_create()` builds two namespaces with veth and team devices; `team_test_mode_tx_enablement()` expects TX disablement to block transmission entirely, while `team_test_mode_rx_enablement()` expects packets to transmit but not be received. Dependencies: `net/lib.sh`, `team_lib.sh`, forwarding `tcpdump_*` helpers, `teamnl`, `tcpdump`, `ping`. Integration role: focused behavior test for decoupled port enablement semantics. Risks/study notes: packet detection uses `tcpdump` string matching on ICMP output, so formatting changes or packet timing can affect results.
