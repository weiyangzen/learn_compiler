# Research: sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra.h

Source group: `group-003065-3c3ffc6a1039`
Grouped report: `Docs/researches/groups/group-003065-3c3ffc6a1039_research.md`

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra.h`
- Purpose: shared Tegra pinctrl ABI/header defining runtime structs, pinconf enums/packing, pingroup schema, and SoC descriptor schema.
- Important symbols/configuration: `struct tegra_pmx`, `struct tegra_pingroup_config`, `enum tegra_pinconf_param`, `TEGRA_PINCONF_PACK/UNPACK`, `struct tegra_function`, `struct tegra_pingroup`, and `struct tegra_pinctrl_soc_data`.
- Dependencies: kernel device/pinctrl types; the flexible array `pingroup_configs[]` uses `__counted_by`.
- Integration role: contract between the generic Tegra backend and per-SoC table files. The detailed `tegra_pingroup` bitfield/offset model is what lets the core stay table-driven.
- Risks: many fields use `-1` as “unsupported”; correct behavior depends on every SoC table populating those sentinels consistently. `funcs[4]` hardcodes a four-choice mux model into the data ABI.
- Study notes: the comments are strong documentation for how to interpret SoC tables. `sfsel_in_mux` is especially important because GPIO/SFIO ownership is mediated through the mux register on some chips.
