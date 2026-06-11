# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/phy.h

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/phy.h`
- Purpose: PHY-facing constants and public API for the b43legacy driver.
- Important symbols: antenna enums, interference-mode enums, PHY register routing macros (`B43legacy_PHY_OFDM`, `B43legacy_PHY_EXTG`), OFDM/G-PHY register definitions, version masks, and exported control functions such as `b43legacy_phy_init()`, `b43legacy_phy_xmitpower()`, and `b43legacy_power_saving_ctl_bits()`.
- Dependencies/integration: included by PHY, radio, sysfs, and TX/RX code; it is the shared ABI for register numbers and PHY service entry points inside the driver.
- Risks: several duplicated declarations (`b43legacy_put_attenuation_into_ranges`) and ambiguous comments (`FIXME rename`) show that parts of the register map are only partially understood.
- Study notes: use this file as the map from raw register numbers in `phy.c/radio.c` to semantic names; it makes the revision-specific code more readable.
