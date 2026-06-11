# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hwrm_lib.c

Source group: `group-002401-20a2b5cea9bb`
Grouped report: `Docs/researches/groups/group-002401-20a2b5cea9bb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hwrm_lib.c`
- Purpose: typed HWRM operation library for device/firmware discovery, driver registration, queue/ring reservations, VNIC and filter programming, link management, and stats queries.
- Important symbols: capability/setup entry points such as `bnge_hwrm_ver_get()`, `bnge_hwrm_func_qcaps()`, `bnge_hwrm_vnic_qcaps()`, `bnge_hwrm_func_resc_qcaps()`, `bnge_hwrm_reserve_rings()`, `bnge_hwrm_phy_qcaps()`, `bnge_update_link()`, `bnge_hwrm_set_pause()`, `bnge_hwrm_stat_ctx_alloc()`, `hwrm_ring_alloc_send_msg()`, `bnge_hwrm_vnic_set_tpa()`.
- Dependencies/integration: wraps `bnge_hwrm.c` transport and writes directly into `bnge_dev`, `bnge_net`, `bnge_vnic_info`, `bnge_hw_resc`, and `bnge_link_info`. It depends heavily on HSI request/response definitions and on helpers from `bnge_resc.c`, `bnge_rmem.c`, and `bnge_link.c`.
- Risks/study notes: this file encodes many firmware capability gates (`fw_cap`, `rss_cap`, `flags_ext`). Some operations intentionally hold request contexts across multiple sends. Error-handling patterns vary: some paths copy responses before drop, some rely on auto-free send semantics. Ring/resource math and VNIC/RSS setup are coupled tightly to later netdev initialization.
