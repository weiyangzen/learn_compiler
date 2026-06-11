# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_dcb.h

Source group: `group-002405-9f1facd53b2a`
Grouped report: `Docs/researches/groups/group-002405-9f1facd53b2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_dcb.h`
- Purpose: declares the internal DCB/DCBX model used by `bnx2x_dcb.c`: app priority state, ETS/COS state, PFC masks, admin configuration, helper macros, and exported entry points.
- Important symbols/configuration: `struct bnx2x_dcbx_port_params` is the core runtime state; `struct bnx2x_dcbx_cos_params` encodes one COS via `bw_tbl`, `pri_bitmask`, `strict`, `pauseable`; `struct bnx2x_config_dcbx_params` mirrors admin/MFW configuration knobs; `LLFC_DRIVER_TRAFFIC_TYPE_MAX` is fixed at 3 (`NW`, `iSCSI`, `FCoE`); `DCBX_COS_MAX_NUM_E2` vs `DCBX_COS_MAX_NUM_E3B0` expresses hardware limits; pause-mask macros like `DCBX_PFC_PRI_GET_PAUSE()` drive most of the scheduling logic.
- Dependencies: pulls protocol/firmware layout definitions from `bnx2x_hsi.h`; relies on `struct bnx2x` from the main driver and on many DCBX constants/macros defined in HSI headers.
- Integration role: this header is the shared contract between DCB negotiation/parsing code and the rest of the driver. It defines the fields later consumed by link setup, traffic-class mapping, and `dcbnl` exposure.
- Risks: the code hard-limits supported COSes to 3 (`BNX2X_MAX_COS_SUPPORT`) even though comments mention possible extension to 6; many macros assume priority bitmaps fit in 8 bits and that invalid priorities are filtered before shifting; the heavy macro style hides invariants that callers must preserve.
- Study notes: understand this file first before reading `bnx2x_dcb.c`; the runtime model is “traffic type -> priority -> PG -> COS”, with `pfc.priority_non_pauseable_mask` controlling how priorities split into lossless/lossy groups.
