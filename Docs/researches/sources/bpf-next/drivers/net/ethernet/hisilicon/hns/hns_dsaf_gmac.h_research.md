# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_gmac.h

Source group: `group-002462-3934f08f2e6c`
Grouped report: `Docs/researches/groups/group-002462-3934f08f2e6c_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_gmac.h`
- Purpose: small GMAC-specific definition header.
- Important symbols/config: `enum hns_port_mode` is the hardware mode encoding used by info/readback and link programming; `enum hns_gmac_duplex_mdoe` models duplex state; `ETH_GMAC_DUMP_NUM` fixes the register-dump size at 96.
- Dependencies/integration: consumed by `hns_dsaf_gmac.c` and the generic MAC layer for port-mode interpretation.
- Risks/study notes: the enum values are part of the hardware programming contract. `ETH_GMAC_DUMP_NUM` must match the exact output shape of `hns_gmac_get_regs()`.
