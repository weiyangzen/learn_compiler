# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/lo.h

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/lo.h`
- **Purpose:** Public types/constants for G-PHY local oscillator calibration.
- **Important symbols/config:** `struct b43_loctl`, `struct b43_lo_calib`, `struct b43_txpower_lo_control`, `B43_DC_LT_SIZE`, and expiry constants `B43_LO_CALIB_EXPIRE`, `B43_LO_PWRVEC_EXPIRE`, `B43_LO_TXCTL_EXPIRE`.
- **Integration role:** Defines the cached calibration model used by `lo.c` and referenced through PHY state elsewhere.
- **Dependencies:** Relies on attenuation list/types from `phy_g.h`.
- **Risks:** Expiry timing is part of functional behavior; the comments show these are tuned to periodic maintenance cadence.
- **Study notes:** Read this before `lo.c` to understand the cache/table model: per-attenuation calibration list plus optional hardware DC lookup table.
