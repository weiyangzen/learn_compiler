# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_qos.c

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_qos.c`
- Purpose: QoS/tc offload implementation for rev1-class ENETC: TAPRIO/Qbv, CBS, ETF/TSD, and PSFP/802.1Qci stream identification/filtering/gating/metering.
- Important symbols/configuration: `enetc_setup_tc_taprio()` programs gate control lists through CBD commands and toggles `ENETC_PTGCR_TGE`; `enetc_setup_tc_cbs()` computes bandwidth and hi-credit register values; `enetc_setup_tc_txtime()` toggles `ENETC_PTCTSDR`; PSFP state is managed through global `epsfp` and helpers like `enetc_streamid_hw_set()`, `enetc_streamfilter_hw_set()`, `enetc_streamgate_hw_set()`, `enetc_flowmeter_hw_set()`, `enetc_psfp_parse_clsflower()`.
- Dependencies/integration: uses legacy CBDR command path and many hardware table structures from `enetc_hw.h`; called from PF netdev `.ndo_setup_tc`; interacts with MAC Merge and scheduler speed state in `priv`.
- Risks/study notes: PSFP state is global static, not per-device, so multi-port coordination relies on `dev_bitmap` and shared lists/bitmaps; only a constrained flower action/match subset is offloaded; TSD and Qbv are explicitly mutually exclusive in hardware; many resource limits come from `priv->psfp_cap` and hardware table sizes.
