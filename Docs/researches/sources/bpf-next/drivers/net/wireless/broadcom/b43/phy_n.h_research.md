# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_n.h

Source group: `group-002777-719a6b959a3d`
Grouped report: `Docs/researches/groups/group-002777-719a6b959a3d_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_n.h`
Purpose: master N-PHY register map and state definitions for Broadcom 802.11n support. Most of the file is symbolic register/bitfield naming so implementation code can program PHY/RF blocks without hardcoded offsets.

Important symbols/configuration: `B43_NPHY_*` covers BB config, gain/clip thresholds, RF control sequencers, IQ/TSSI/TX power control, radar, filter coefficients, and rev-specific aliases like `B43_NPHY_REV3_*` / `B43_NPHY_REV7_*`. Data structures hold persistent calibration/runtime state: `b43_chanspec`, `b43_phy_n_iq_comp`, RSSI/TX/RX cal caches, `b43_phy_n_txpwrindex`, `b43_phy_n_pwr_ctl_info`, and the large `struct b43_phy_n` driver-private N-PHY state.

Dependencies: includes `phy_common.h` and `ppr.h`; uses `enum nl80211_channel_type`, `u8/u16/u32/s8/s16/s32`, `bool`, and forward declarations `struct b43_wldev`, `struct b43_phy_operations`. `struct b43_phy_n` embeds `struct b43_ppr`.

Integration role: shared ABI between N-PHY logic, radio/channel tables, calibration paths, and TX power control. `extern const struct b43_phy_operations b43_phyops_n;` is the handoff point to the rest of the driver.

Risks: many rev-overloaded register aliases share offsets; misuse across PHY revisions can silently program the wrong hardware behavior. The state struct is large and calibration-heavy, so partial initialization or stale cache reuse would be risky.

Study notes: read this as a hardware contract, not logic. Group registers by subsystem (`RFCTL`, gain/clip, `TXPCTL`, IQ cal) and track which fields in `struct b43_phy_n` mirror which register families.
