# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge.h

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge.h`
- Primary BNGE driver header: device identity/versioning, firmware capability bits, queue/RSS/PHY feature constants, the central `struct bnge_dev`, auxiliary-device wrapper types, and doorbell helpers.
- Key symbols are `struct bnge_dev`, `struct bnge_pf_info`, `enum BNGE_FW_CAP_*`, `enum BNGE_EN_*`, `enum BNGE_RSS_CAP_*`, `bnge_is_roce_en`, `bnge_is_agg_reqd`, `bnge_writeq`, and `bnge_db_write`. `struct bnge_dev` aggregates PCI/MMIO, HWRM state, resource counts, link state, devlink-visible strings, and auxiliary-device state.
- Depends on Broadcom HSI (`linux/bnge/hsi.h`), plus `bnge_rmem.h`, `bnge_resc.h`, and `bnge_auxr.h`; `bnge_is_agg_reqd()` also depends on a `struct bnge_net` definition not shown here. This header is the shared ABI across all BNGE source files.
- Risks/study notes: many fields are firmware-populated and cross-coupled with unseen modules; `bnge_is_agg_reqd()` reaches into netdev private state from a device-level header; 32-bit doorbell writes rely on a spinlock for atomicity, which is correctness-critical for HW command ordering.
