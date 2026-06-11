# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_ethtool.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_ethtool.c`
- Purpose and symbols: ethtool/statistics implementation. It defines the hardware counter layout, periodically snapshots 32-bit counters into 64-bit software accumulators, exposes stats strings/counts, maps counters into standard MAC/RMON structs, and advertises timestamping capabilities.
- Integration, risks, study notes: depends on per-port switch stats, phylink, and PTP clock presence. Two visible suspicious mappings stand out: `FrameCheckSequenceErrors` sums `SYS_COUNT_RX_CRC` twice instead of using the PMAC CRC counter, and RMON hist bucket 6 reuses the 1024-1526 counters instead of jumbo counters for both RX and TX.
