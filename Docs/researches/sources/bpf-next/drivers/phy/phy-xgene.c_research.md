# Research: sources/bpf-next/drivers/phy/phy-xgene.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/phy-xgene.c`
- Purpose: large AppliedMicro X-Gene multipurpose PHY driver implementing indirect CMU/SerDes register access and extensive SATA tuning/calibration logic; the file explicitly says only Gen3 SATA with external clock is currently supported.
- Important symbols: `struct xgene_phy_ctx`, `struct xgene_sata_override_param`, indirect access helpers `sds_wr()/sds_rd()`, CMU/SerDes helpers, `xgene_phy_hw_init_sata()`, and calibration flow such as `xgene_phy_gen_avg_val()`.
- Dependencies/integration: uses MMIO to an SDS block, optional clock, DT override arrays (`apm,*` properties), module parameter `preA3Chip`, and generic PHY xlate where `args[0]` selects a mode enum.
- Risks/study notes: the xlate path accepts multiple mode IDs, but initialization only supports `MODE_SATA`; other modes fail later. The code contains many hard-coded magic values and several calibration failures only log and continue, so partial bring-up is possible.
