# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_mii_cfg.c

Source group: `group-002668-e7aa8f12677e`
Grouped report: `Docs/researches/groups/group-002668-e7aa8f12677e_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_mii_cfg.c`
- Purpose: small register-programming helper layer for MII/MIIG runtime configuration: IPG, MTU frame bounds, RGMII duplex/speed/in-band bits, and interface mode selection.
- Important symbols: `icssg_mii_update_ipg()`, `icssg_mii_update_mtu()`, `icssg_update_rgmii_cfg()`, `icssg_miig_set_interface_mode()`, `icssg_rgmii_get_speed()`, `icssg_rgmii_get_fullduplex()`.
- Dependencies: uses register offsets and bitfields from `icssg_mii_rt.h`; caller passes `struct regmap *` and `struct prueth_emac *`.
- Integration role: invoked from config and link-adjust paths so higher-level code does not open-code MIIG register masks.
- Risks: `icssg_mii_update_ipg()` preserves `TX_IPG0` around a `TX_IPG1` write, implying hardware side effects/order sensitivity; `icssg_miig_set_interface_mode()` ends with a readback but ignores the value, so it only acts as a posted-write flush.
- Study notes: duplex/speed values are encoded differently between firmware command words and MIIG register bitfields; SR1 speed-setting code reuses the getter helpers.
