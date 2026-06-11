# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_ethtool.c

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_ethtool.c`
- Purpose: main ethtool surface for vNICs and representor-like ports. It covers driver info, ringparam/channel/coalesce configuration, stats enumeration and collection, RSS key/indir/field control, flow-steering rule translation, BAR register dumps, debug dump plumbing, module EEPROM access, link/FEC/pause settings, MAC EEPROM emulation through NSP HWINFO, and self-tests.
- Integration/risk/study notes: this file bridges many subsystems: BAR stats via `nfp_net_ctrl.h`, TLV stats (`nn->tlv_caps`), NSP/ETH table management, SR-IOV-like flow rules, debug dumps, and per-app port stats. Risks are high because user-triggered control paths reprogram hardware live; pay attention to bounds/rounding in ring/channel changes, supported-mask validation in RX flow rules, and the dual legacy-vs-TLV stats path.
