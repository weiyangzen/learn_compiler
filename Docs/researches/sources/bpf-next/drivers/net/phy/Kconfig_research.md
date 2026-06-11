# Research: sources/bpf-next/drivers/net/phy/Kconfig

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/Kconfig`
- Purpose: top-level Kconfig for PHY infrastructure and per-vendor PHY drivers. It defines core enablement (`PHYLIB`, `PHYLINK`, `SWPHY`, `SFP`, `FIXED_PHY`, `PHY_PACKAGE`) and then the selectable driver inventory.
- Important configuration: many drivers are simple `tristate`s, but some encode real build/runtime coupling: `PHYLINK` selects `PHYLIB` and `SWPHY`; `SFP` depends on `I2C && PHYLINK`; `RUST_PHYLIB_ABSTRACTIONS` gates Rust PHY drivers and requires built-in `PHYLIB=y`; `AX88796B_RUST_PHY` switches the Asix implementation flavor; `BCM54140_PHY`, `MICREL_PHY`, `MICROSEMI_PHY`, `NXP_*` options pull in hwmon/PTP/MACSEC-related helpers.
- Integration/risk notes: this file is the feature matrix for the entire subtree, including nested vendor submenus via `source`. Study the hidden symbols (`BCM_NET_PHYLIB`, `BCM_NET_PHYPTP`, `OPEN_ALLIANCE_HELPERS`) because several drivers rely on `select` rather than direct user choice.
