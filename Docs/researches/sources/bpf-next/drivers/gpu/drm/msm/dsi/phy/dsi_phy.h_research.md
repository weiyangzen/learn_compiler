# Research: sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy.h

Source group: `group-001719-355686994479`
Grouped report: `Docs/researches/groups/group-001719-355686994479_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy.h`
- Purpose: shared interface/header for all MSM DSI PHY implementations.
- Important symbols: `struct msm_dsi_phy_ops` defines the pluggable backend API; `struct msm_dsi_phy_cfg` carries regulator lists, PLL limits, quirks, MMIO identity, and optional lane/regulator blocks; `struct msm_dsi_dphy_timing` is the cross-generation timing payload including `shared_timings` and v2-only fields; `struct msm_dsi_phy` is the live device state used across the driver family.
- Dependencies/configuration: pulls clock IDs from `dt-bindings/clock/qcom,dsi-phy-28nm.h`, shared DSI types from `dsi.h`, and Linux clk/regulator types.
- Integration role: all generation-specific `.c` files export one or more `msm_dsi_phy_cfg` instances declared here; common code only knows this header-level ABI.
- Risks: `msm_dsi_dphy_timing` mixes universal and generation-specific fields, so consumers must know which fields are meaningful; `NUM_PROVIDED_CLKS` assumes exported clock enum layout from the binding header.
- Study notes: `cfg->quirks`, `cfg->has_phy_lane`, and `cfg->has_phy_regulator` are the main switches that shape probe/enable behavior; `phy->tuning_cfg` is opaque and owned by individual PHY backends.
