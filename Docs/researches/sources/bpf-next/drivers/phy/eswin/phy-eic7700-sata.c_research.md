# Research: sources/bpf-next/drivers/phy/eswin/phy-eic7700-sata.c

Source group: `group-002975-bd814b3aed9f`
Grouped report: `Docs/researches/groups/group-002975-bd814b3aed9f_research.md`

## `sources/bpf-next/drivers/phy/eswin/phy-eic7700-sata.c`
Purpose: SATA PHY driver for ESWIN EIC7700, programming a small set of PHY/LOS/MPLL registers and waiting for a ready bit after reset release.

Important symbols/configuration: `struct eic7700_sata_phy` stores per-speed TX amplitude and pre-emphasis arrays, one reset, one clock, and a MMIO regmap. Default tuning constants exist for Gen1/2/3 amplitude and pre-emphasis; DT can override them with `eswin,tx-amplitude-tuning` and `eswin,tx-preemph-tuning`. `eic7700_sata_phy_init()` is the full bring-up path.

Dependencies: generic PHY, regmap-mmio, reset, clock, OF properties. The probe intentionally uses `platform_get_resource` + `devm_ioremap` instead of `devm_platform_ioremap_resource()` because the address range overlaps another driver’s claimed region.

Integration role: `probe` maps the overlapping region, creates a regmap, loads optional tuning arrays, gets `"phy"` clock and reset array, creates one PHY, and registers an OF provider. `init` enables the clock, programs several registers, deasserts reset, then polls `SATA_P0_PHY_STAT` for `SATA_P0_PHY_READY`. `exit` reasserts reset and disables the clock.

Risks: no range checking on DT tuning values before packing them into register fields. Error path after reset deassertion only disables the clock; it does not reassert reset. The overlapping-resource comment is important for integration since ownership assumptions differ from normal platform MMIO drivers.

Study notes: focus on `eic7700_sata_phy_init()` for actual hardware sequencing and on `eic7700_get_tuning_param()` for board-specific knobs.
