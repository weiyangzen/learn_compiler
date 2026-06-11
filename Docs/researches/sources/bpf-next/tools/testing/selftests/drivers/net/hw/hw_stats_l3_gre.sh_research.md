# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/hw_stats_l3_gre.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/hw_stats_l3_gre.sh`
Purpose: extend L3 stats validation to GRE tunnel netdevices (`g1a`, `g2a`) using the shared flat IP-tunnel topology from `ipip_lib.sh`. It enables `l3_stats` on both GRE devices, sends 21 IPv4 packets to compensate for first-packet trapping, and verifies tx/rx packet counters rise by at least 20; risk note: only no-key GRE is covered and only IPv4 traffic is exercised.
