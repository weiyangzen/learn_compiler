# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe.h

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe.h`
- Purpose: master private header for the AMD XGBE 10GbE driver, defining queue/ring sizing, register-facing constants, device capabilities, and nearly all driver-private state/ops types.
- Important symbols/config: descriptor/ring limits (`XGBE_TX_DESC_CNT`, `XGBE_RX_DESC_CNT`), PHY/autoneg enums, RSS/PTP/VXLAN/DCB knobs, `struct xgbe_prv_data`, and the ops tables (`xgbe_hw_if`, `xgbe_phy_if`, `xgbe_desc_if`, `xgbe_i2c_if`) that decouple hardware/version-specific code.
- Dependencies/integration: tightly bound to netdev, phylib, ethtool, PTP, DCB, DMA, NAPI, debugfs, and Linux device model plumbing; other source files will populate these interfaces and operate on `xgbe_prv_data`.
- Risks/study notes: this header is effectively the driver ABI between submodules, so field layout and helper macros are high-impact; `XGBE_GET_DESC_DATA` assumes power-of-two descriptor counts; there is a duplicated `xgbe_get_rx_tstamp` prototype, which is harmless but suggests header drift.
