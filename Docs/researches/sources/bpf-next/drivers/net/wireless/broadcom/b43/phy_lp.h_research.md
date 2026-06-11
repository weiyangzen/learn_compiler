# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_lp.h

Source group: `group-002775-67b2bd777689`
Grouped report: `Docs/researches/groups/group-002775-67b2bd777689_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_lp.h`

This header is the LP-PHY register and state definition surface for the `b43` Broadcom wireless driver. Its primary purpose is to give the LP PHY implementation stable symbolic names for PHY-register addresses, radio-register addresses, TX power-control modes, and the per-device runtime state carried in `struct b43_phy_lp`. It is a hardware-description header rather than executable logic.

Important symbols and configuration:
- `B43_LPPHY_*` defines map LP PHY CCK and OFDM register offsets through `B43_PHY_CCK(...)` and `B43_PHY_OFDM(...)`. The naming groups are meaningful: status/control (`*_RX_STAT*`, `*_BBCONFIG`, `*_RESET_CTL`), calibration (`*_IQLO_CAL_*`, `*_TEMPSENSE_*`), power control (`B43_LPPHY_TX_PWR_CTL_*`), lookup/table access (`*_TABLE_ADDR`, `*_TABLEDATA*`), and timing/CRS/radar handling.
- `B43_LPPHY_TX_PWR_CTL_CMD_MODE` plus `_OFF/_SW/_HW` are the only visible bitfield masks in the file; they encode hardware register values, while `enum b43_lpphy_txpctl_mode` provides the driver-side semantic mode.
- `B43_LP_RADIO`, `B43_LP_NORTH`, and `B43_LP_SOUTH` decorate raw radio register numbers. `B43_LP_SOUTH` ORs `0x4000`, implying bank/side selection is encoded in the register address itself.
- `B2062_*` and `B2063_*` define large radio-register maps for distinct Broadcom radio chips. `2062` is split into north/south banks; `2063` uses a flat map.
- `struct b43_phy_lp` is the core software state block. Key fields track TX power policy (`txpctl_mode`, `tx_pwr_idx_over`), band-specific limits and isolation (`*_med_band`, `*_low_band`, `*_hi_band`), calibration artifacts (`txpa*`, `tx_iqloc_best_coeffs`, `dig_flt_state`, `full_calib_chan`, `rc_cap`), RSSI/TSSI bookkeeping (`rx_pwr_offset`, `tssi_tx_count`, `tssi_idx`, `tssi_npt`, `rssi_*`), CRS disable flags, PLL divisor (`pdiv`), and current channel/antenna/tone settings.

Dependencies and integration role:
- The file depends on earlier `b43` infrastructure for `B43_PHY_CCK`, `B43_PHY_OFDM`, fixed-width kernel types like `u8/u16/s16/s8`, `bool`, and forward declarations such as `struct b43_phy_operations`.
- `extern const struct b43_phy_operations b43_phyops_lp;` makes this header part of the PHY-backend plug-in boundary: LP-PHY-specific code elsewhere will publish ops through this symbol, and generic `b43` core code will consume it.
- The register macros are ABI-like within the driver: other LP PHY source files will use them to read/write hardware consistently. Any mismatch here directly affects device programming.

Risks and notable caveats:
- The header itself flags uncertainty with `FIXME` comments in `struct b43_phy_lp`: unknown usage, uncertain array size for `tx_max_rate*`, and unspecified initial values for `tssi_idx`, `tssi_npt`, `tgt_tx_freq`, and `tx_pwr_idx_over`. Those are concrete maintenance risks because they imply partially reverse-engineered behavior.
- This file is register-dense and manually curated; copy/paste or naming drift is a real hazard. Some names are opaque (`B43_LPPHY_4C3`, `4C4`, `4C5`) and comments admit unknown purpose.
- The same conceptual feature appears in both hardware-facing masks and software enums; callers must translate correctly rather than assuming enum values equal register encodings.
- Banked radio addressing for 2062 means accidental use of north vs south macros would silently target different hardware blocks.

Study notes:
- Read this as a hardware map plus driver state schema. The most valuable clusters to trace in implementation are TX power control (`B43_LPPHY_TX_PWR_CTL_*`, `enum b43_lpphy_txpctl_mode`, TSSI fields), calibration (`IQLO`, `TEMPSENSE`, `tx_iqloc_best_coeffs`, `dig_flt_state`), and radio access (`B2062_*`/`B2063_*`).
- The comment taxonomy is informative: “used during BB init”, “status”, “control”, “override”, and “lookup” hint at call sites to search for in LP PHY implementation files.
- For code-reading, separate three layers mentally: PHY registers (`B43_LPPHY_*`), radio registers (`B2062_*`/`B2063_*`), and cached software state (`struct b43_phy_lp`). That division likely matches initialization, calibration, and runtime tuning paths in the corresponding `.c` files.
