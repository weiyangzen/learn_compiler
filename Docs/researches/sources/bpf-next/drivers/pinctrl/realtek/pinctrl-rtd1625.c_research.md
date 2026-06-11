# Research: sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd1625.c

Source group: `group-003037-35f758ed7a43`
Grouped report: `Docs/researches/groups/group-003037-35f758ed7a43_research.md`

## `sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd1625.c`
- Purpose: SoC-specific pinctrl description for Realtek RTD1625, split into four pin domains (`iso`, `isom`, `ve4`, `main2`) and registered as one `platform_driver`.
- Important symbols: per-domain pin enums and `pinctrl_pin_desc` tables, `rtd1625_*_pin_groups`, `rtd1625_*_pin_functions`, mux tables (`rtd1625_*_muxes`), pin config tables (`*_configs`, `*_sconfigs`), register coverage (`*_reg_ranges`), and four `rtd_pinctrl_desc` instances selected by OF compatible string.
- Dependencies: Linux pinctrl/platform/of APIs plus Realtek-local abstractions from `pinctrl-rtd.h` such as `RTK_PIN_MUX`, `RTK_PIN_CONFIG*`, `RTK_PIN_SCONFIG`, `rtd_pinctrl_probe`, and `realtek_pinctrl_pm_ops`.
- Integration role: pure data-driven hardware description; `rtd1625_pinctrl_probe()` just fetches the matched descriptor and hands it to the shared Realtek probe path. Device tree compatibility decides which register bank/domain is instantiated.
- Risks: this file is almost entirely cross-referenced string/table data, so consistency bugs are easy. Visible examples worth checking are `"spdif_sel"` in `rtd1625_iso_spdif_in_coaxial_groups` with no matching pin/group shown here, and `aupu0/aupu1_*` names in `main2` where nearby naming uses `aucpu*`; either can break function/group lookup if the shared framework expects exact string matches.
- Study notes: selector pins like `hi_width`, `sf_en`, `*_loc`, and voltage-select pins are modeled as pseudo-pins with mux entries, not normal GPIOs. `configs` and `sconfigs` show which pads support richer electrical settings versus simple mux-only control.
