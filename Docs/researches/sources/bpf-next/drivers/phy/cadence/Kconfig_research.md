# Research: sources/bpf-next/drivers/phy/cadence/Kconfig

Source group: `group-002974-715e234932e4`
Grouped report: `Docs/researches/groups/group-002974-715e234932e4_research.md`

## `sources/bpf-next/drivers/phy/cadence/Kconfig`
- Purpose: Kconfig menu entries for Cadence PHY drivers in this directory.
- Important symbols/configuration: defines `PHY_CADENCE_TORRENT`, `PHY_CADENCE_DPHY`, `PHY_CADENCE_DPHY_RX`, `PHY_CADENCE_SIERRA`, and `PHY_CADENCE_SALVO`, each as `tristate`.
- Dependencies: all options require OF and MMIO support; specific drivers additionally require `COMMON_CLK` or `RESET_CONTROLLER`. Most select `GENERIC_PHY`; D-PHY variants also select `GENERIC_PHY_MIPI_DPHY`.
- Integration role: controls build inclusion and module generation, matching the `Makefile` object list.
- Risks: dependency differences matter. For example Sierra requires reset-controller support while Salvo does not; enabling mismatched configs can compile out needed drivers without obvious runtime clues.
- Study notes: this file is the build-time inventory for the Cadence subset and maps directly to the compiled objects in the next file.
