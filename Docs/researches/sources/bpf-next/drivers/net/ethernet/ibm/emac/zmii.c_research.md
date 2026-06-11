# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/zmii.c

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/zmii.c`
Purpose: platform driver for the ZMII bridge block handling MII/RMII/SMII mode selection, speed control, and MDIO routing.

- Important symbols: `zmii_attach`, `zmii_detach`, `zmii_get_mdio`, `zmii_put_mdio`, `zmii_set_speed`, `zmii_probe`, `zmii_dump_regs`.
- Configuration: supports `PHY_INTERFACE_MODE_MII`, `RMII`, `SMII`, and legacy autodetection from firmware-programmed `FER` when mode is unspecified. The bridge forces one common mode for all users.
- Dependencies: uses `zmii.h` plus `core.h` for debug and ethtool headers; depends on OF/platform/ioremap APIs.
- Integration role: `core.c` may attach an EMAC to ZMII for interface-mode setup or MDIO sharing, especially on older boards using MII-family PHY connections.
- Risks: autodetection from boot firmware state is backward-compatibility behavior and can surprise board ports. `zmii_get_mdio()`/`zmii_put_mdio()` hold/release a mutex across caller operations, so mispaired calls would deadlock or unlock incorrectly.
- Study notes: contrast with RGMII: ZMII has shared bridge-wide mode state, while RGMII primarily configures per-input function and speed.
