# Research: sources/bpf-next/drivers/net/ethernet/actions/Kconfig

Source group: `group-002380-da7b47af8ae8`
Grouped report: `Docs/researches/groups/group-002380-da7b47af8ae8_research.md`

## `sources/bpf-next/drivers/net/ethernet/actions/Kconfig`
- Purpose: vendor submenu for Actions Semi Ethernet drivers.
- Important symbols/config: `NET_VENDOR_ACTIONS` gate and `OWL_EMAC` tristate.
- Dependencies: vendor menu depends on `ARCH_ACTIONS || COMPILE_TEST`; `OWL_EMAC` selects `PHYLIB`.
- Integration role: exposes the single in-tree Actions Ethernet MAC in this subset, `owl-emac`.
- Risks: minimal; no explicit `MDIO` select here, so PHY/MDIO behavior depends on broader networking selections and the driver’s direct use of PHY APIs.
- Study notes: enabling the vendor menu alone does not build anything; `OWL_EMAC` must also be selected.
