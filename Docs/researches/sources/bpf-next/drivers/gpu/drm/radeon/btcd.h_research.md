# Research: sources/bpf-next/drivers/gpu/drm/radeon/btcd.h

Source group: `group-001773-ff22fb2242d9`
Grouped report: `Docs/researches/groups/group-001773-ff22fb2242d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/btcd.h`

Purpose: Register-definition header for BTC-family power-management, memory-controller, ULV, and PCIe link-control programming.

Important symbols/configuration:
- Power-management control register and bitfields: `GENERAL_PWRMGT`, `ENABLE_GEN2PCIE`, `VOLT_PWRMGT_EN`, `DYN_SPREAD_SPECTRUM_EN`, `AC_DC_SW`.
- Current DPM profile register: `TARGET_AND_CURRENT_PROFILE_INDEX` with `CURRENT_PROFILE_INDEX_*`.
- BIF/CG handshake fields: `CG_BIF_REQ_AND_RSP`, `CG_CLIENT_REQ`, etc.
- ULV and deep-sleep controls: `SCLK_PSKIP_CNTL`, `CG_ULV_CONTROL`, `CG_ULV_PARAMETER`.
- Memory-controller timing and refresh registers: `MC_ARB_*`, `MC_SEQ_*`, `MC_PMG_*`, LP variants, and bitfield macros like `POWERMODE0()` and `STATE0()`.
- SMC-stop polling register: `LB_SYNC_RESET_SEL`.
- PCIe speed-control register fields: `PCIE_LC_SPEED_CNTL`, `LC_GEN2_EN_STRAP`, `LC_HW_VOLTAGE_IF_CONTROL`, `LC_OTHER_SIDE_SUPPORTS_GEN2`, etc.

Dependencies:
- Pure macro header; consumed by `btc_dpm.c` and any other ASIC-specific code touching these MMIO registers.
- Assumes the broader driver provides `RREG32`, `WREG32`, `WREG32_P`, and PCIe-port register helpers.

Integration role:
- Supplies the ABI-like register interface that the BTC DPM code writes directly. Without it, the large register tables and control paths in `btc_dpm.c` would be unreadable.

Risks:
- No type safety or register grouping; callers can easily mix raw addresses and bitfields incorrectly.
- Some macros use hard-coded shifts/masks with no validation, so errors propagate silently into MMIO writes.

Study notes:
- Best read alongside `btc_dpm.c`: many “magic” values in the triplet arrays correspond to these registers even when not symbolized there.
- The LP timing register pairs explain the MC table postprocessing and ULV DRAM-timing code paths.
