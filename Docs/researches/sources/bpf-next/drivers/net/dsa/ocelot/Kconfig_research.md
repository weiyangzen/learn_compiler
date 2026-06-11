# Research: sources/bpf-next/drivers/net/dsa/ocelot/Kconfig

Source group: `group-002373-61ecee5b3fed`
Grouped report: `Docs/researches/groups/group-002373-61ecee5b3fed_research.md`

## `sources/bpf-next/drivers/net/dsa/ocelot/Kconfig`
- Purpose: build-time configuration for the Ocelot/Felix DSA family.
- Important symbols/configuration:
  - `NET_DSA_MSCC_FELIX_DSA_LIB`: hidden umbrella tristate for the shared Felix library.
  - `NET_DSA_MSCC_OCELOT_EXT`: external SPI-controlled Ocelot switch support; selects `MFD_OCELOT`, `MDIO_MSCC_MIIM`, Ocelot switch lib, and both Ocelot taggers.
  - `NET_DSA_MSCC_FELIX`: PCI/NXP LS1028A Felix support; depends on PCI, Freescale vendor support, optional PTP, and `NET_SCH_TAPRIO`.
  - `NET_DSA_MSCC_SEVILLE`: embedded Seville platform support with similar library/tagger selects.
- Dependencies:
  - Kconfig ties these drivers to DSA core, transport buses (`SPI`, `PCI`), vendor families, and optional PTP/TAPRIO subsystems.
- Integration role:
  - Decides which transport-specific front-ends are built on top of the shared `felix.c` library.
- Risks:
  - `NET_DSA_MSCC_FELIX_DSA_LIB` has no prompt and only exists via `select`, so its enablement is indirect.
  - `NET_DSA_MSCC_FELIX` explicitly tolerates `NET_SCH_TAPRIO=n`; that means taprio-aware code exists in the source but may be unavailable at build time elsewhere.
- Study notes:
  - The Kconfig structure mirrors the code split: one shared library plus thin chip/platform wrappers.
