# Research: sources/bpf-next/drivers/phy/Makefile

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/phy/Makefile`
- Purpose: build manifest for the PHY subsystem root.
- Important symbols/config: maps high-level Kconfig symbols to core objects (`phy-core.o`, `phy-core-mipi-dphy.o`, helper/test objects) and several standalone drivers such as `phy-google-usb.o` and `phy-xgene.o`.
- Integration role: when `CONFIG_GENERIC_PHY` is enabled, it also descends into vendor subdirectories (`allwinner/`, `amlogic/`, `qualcomm/`, etc.), so subtree build participation is centralized here.
- Dependencies: pure kbuild wiring; no runtime behavior.
- Risks/study notes: vendor directories are only traversed under `CONFIG_GENERIC_PHY`, so vendor Kconfig entries selecting `GENERIC_PHY` are critical. Direct root-level PHY drivers outside subdirectories remain individually gated by their own config symbols.
