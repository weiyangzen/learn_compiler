# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hwrm_lib.h

Source group: `group-002401-20a2b5cea9bb`
Grouped report: `Docs/researches/groups/group-002401-20a2b5cea9bb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hwrm_lib.h`
- Purpose: declaration header for the typed HWRM operation library and a few convenience aliases for HSI enable/flag bits.
- Important symbols: prototypes for version, reset, driver register/unregister, backing-store, ring reservation, VNIC/filter, link, TPA, and stats operations; macros `BNGE_PLC_EN_JUMBO_THRES_VALID`, `BNGE_PLC_EN_HDS_THRES_VALID`, `BNGE_VNIC_CFG_ROCE_DUAL_MODE`.
- Dependencies/integration: included by `bnge_link.c`, `bnge_netdev.c`, `bnge_rmem.c`, and resource-management code.
- Risks/study notes: duplicated declaration of `bnge_hwrm_vnic_qcaps()` suggests minor header hygiene issues but not behavioral impact.
