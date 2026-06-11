# Research: sources/bpf-next/drivers/gpu/drm/radeon/btc_dpm.h

Source group: `group-001773-ff22fb2242d9`
Grouped report: `Docs/researches/groups/group-001773-ff22fb2242d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/btc_dpm.h`

Purpose: Public header for the BTC-family DPM implementation. It exposes default constants and the cross-file helper/API surface used by the rest of the Radeon driver.

Important symbols/configuration:
- Default tuning constants: `BTC_RLP_UVD_DFLT`, `BTC_RMP_UVD_DFLT`, `BTC_LHP_UVD_DFLT`, `BTC_LMP_UVD_DFLT`.
- Family-specific MGCG defaults: `BARTS_MGCGCGTSSMCTRL_DFLT`, `TURKS_MGCGCGTSSMCTRL_DFLT`, `CAICOS_MGCGCGTSSMCTRL_DFLT`.
- ULV register defaults: `BTC_CGULVPARAMETER_DFLT`, `BTC_CGULVCONTROL_DFLT`.
- Exposes `extern u32 btc_valid_sclk[40];`.
- Declares helpers for arb register capture, hardware-sequence programming, blacklist skipping, clock/voltage rule application, DPM state queries, reset, and UVD notification.

Dependencies:
- Includes `radeon.h` and `rv770_dpm.h`, so the API is defined directly in terms of core Radeon DPM structs like `radeon_device`, `radeon_ps`, `rv7xx_pl`, and `radeon_clock_voltage_dependency_table`.

Integration role:
- Bridges generic Radeon DPM code and the BTC-specific implementation in `btc_dpm.c`.
- Centralizes family defaults that are also consumed when constructing SMC state and gating behavior.

Risks:
- The header exports `btc_valid_sclk` as mutable global state rather than `const`, which makes accidental runtime modification possible.
- It exposes helper-level entry points rather than a narrow lifecycle API, so callers can couple to implementation details.

Study notes:
- Useful as a quick index to the externally relevant pieces of `btc_dpm.c`.
- The constants here help decode magic values written into ULV and MGCG-related registers in the `.c` file.
