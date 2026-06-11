# Research: sources/bpf-next/drivers/phy/ti/Makefile

Source group: `group-002990-5c7dd2ff0b43`
Grouped report: `Docs/researches/groups/group-002990-5c7dd2ff0b43_research.md`

## `sources/bpf-next/drivers/phy/ti/Makefile`
Purpose: Kbuild object list for TI PHY drivers.

Important symbols/configuration:
- Straight `obj-$(CONFIG_...) += file.o` mapping for each TI PHY Kconfig symbol.
- Notable mappings: `CONFIG_PHY_AM654_SERDES -> phy-am654-serdes.o`, `CONFIG_PHY_J721E_WIZ -> phy-j721e-wiz.o`, `CONFIG_PHY_TI_GMII_SEL -> phy-gmii-sel.o`.

Dependencies/integration:
- Consumes the Kconfig symbols from the adjacent `Kconfig`.
- Controls which object files are linked into the kernel or built as modules.

Risks:
- No logic here beyond symbol-to-object mapping; correctness depends entirely on matching symbol names with Kconfig entries and source filenames.

Study notes:
- Useful as a quick cross-check for naming consistency and for identifying which source files correspond to each TI PHY feature flag.
