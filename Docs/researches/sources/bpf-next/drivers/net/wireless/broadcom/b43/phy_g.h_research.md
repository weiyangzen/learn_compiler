# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_g.h

Source group: `group-002774-0b86aa7233cd`
Grouped report: `Docs/researches/groups/group-002774-0b86aa7233cd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_g.h`
Purpose: register/macro/structure definitions for G-PHY support; this is the state contract used by `phy_g.c` and generic PHY code.

Important symbols/configuration:
- Register definitions for CCK and extended G PHY blocks such as `B43_PHY_PGACTL`, `B43_PHY_RFOVER`, `B43_PHY_ANALOGOVER`, `B43_PHY_LO_MASK`.
- Helper feature macros: `has_tx_magnification(phy)`, `has_loopback_gain(phy)`.
- Attenuation data types: `struct b43_rfatt`, `struct b43_bbatt`, plus list wrappers and compare helpers.
- TX control bit definitions: `B43_TXCTL_PA3DB`, `B43_TXCTL_PA2DB`, `B43_TXCTL_TXMIX`.
- Core runtime state: `struct b43_phy_g`, including ACI flags, radio-off context, TSSI/NRSSI state, attenuation deltas, LO control pointer, interference stack, and OFDM table address cache.

Dependencies:
- Includes `phy_a.h` for OFDM/A-PHY register definitions and `phy_common.h` transitively through users.
- `struct b43_phy_g` depends on external `struct b43_txpower_lo_control`.

Integration role:
- Defines the per-device state block behind `dev->phy.g`.
- Provides the register namespace and feature predicates that `phy_g.c` uses for hardware sequencing.
- Exposes `b43_phyops_g` and a few G-PHY helper prototypes.

Risks:
- `struct b43_phy_g` is large and mutable; many fields are implicit state machines rather than self-validating types.
- `interfstack` is an untyped packed array with a FIXME comment; misuse would be hard to detect.
- Many fields are sentinel-driven (`0xFFFF`, `0xFF`, `-1000`) rather than strongly modeled.

Study notes:
- Treat this header as the map for `phy_g.c`: register groups plus the lifetime/state layout.
- The compare helpers and feature macros are small but important branch points in TX power logic.
