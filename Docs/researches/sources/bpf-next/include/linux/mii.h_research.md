# Research: sources/bpf-next/include/linux/mii.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/mii.h`
Purpose: common MII helper API for Ethernet drivers using MDIO/MII-compatible PHYs.

Important symbols/configuration:
- `struct mii_if_info` wraps PHY address/masks, duplex/autoneg flags, the owning `net_device`, and MDIO read/write callbacks.
- External helpers cover link checks, restart autoneg, ethtool getters/setters, GMII support probing, media checks, and generic ioctl handling.
- Inline translators convert between MII register bits and ethtool/linkmode representations for 10/100/1000T and 1000Base-X.
- Flow-control helpers: `mii_advertise_flowctrl()` and `mii_resolve_flowctrl_fdx()`.
- `mii_bmcr_encode_fixed()` encodes fixed speed/duplex into BMCR.

Dependencies: uses networking types from `linux/if.h`, `linux/linkmode.h`, and UAPI MII constants. The inline helpers are pure bit-translation logic.

Integration role: lets older/simple MAC drivers implement PHY management without phylib-specific abstractions, especially for ioctl and ethtool compatibility.

Risks:
- Many helpers assume particular interpretation of MII registers; e.g. `mii_nway_result()` hardcodes an IEEE 802.3u priority order with a stated 100T4 exception.
- `if_mii()` directly casts `ifreq` storage; callers must ensure the ioctl command actually carries `mii_ioctl_data`.
- Mixed old `ethtool_cmd` and newer `ethtool_link_ksettings` APIs indicate compatibility layering that can be easy to misuse.

Study notes: this header is a compact atlas of legacy Ethernet advertisement bit translations. It is often the easiest place to confirm how MII and ethtool bitmaps correspond.
