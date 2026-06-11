# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x_vcap_impl.c

Source group: `group-002592-521b2b087bae`
Grouped report: `Docs/researches/groups/group-002592-521b2b087bae_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x_vcap_impl.c`
Purpose: static instance topology for LAN969x VCAP blocks. Important symbols: `lan969x_vcap_inst_cfg[]` partitions IS0 into three CLM instances and IS2 into two instances with chain-ID ranges, map IDs, block numbers, and ingress flags; ES0/ES2 are described as simpler egress blocks with counts only. Dependencies/integration: referenced from `lan969x.h`, exported through `lan969x_consts.vcaps_cfg`, and consumed by shared Sparx5 VCAP core. Study note: unlike LAN966x, this file contains no operational logic; it is pure platform layout data that drives rule placement and lookup/chaining semantics.
