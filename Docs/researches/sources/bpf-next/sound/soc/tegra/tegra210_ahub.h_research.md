# Research: sources/bpf-next/sound/soc/tegra/tegra210_ahub.h

Source group: `group-004397-58ca02e8eedd`
Grouped report: `Docs/researches/groups/group-004397-58ca02e8eedd_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_ahub.h`
- Purpose: Macro-heavy AHUB/XBAR definition header that encodes register layout, mux numbering, and code-generation helpers for controls/widgets/DAIs.
- Important symbols/config: Per-SoC XBAR part sizes and masks, max register calculations, `MUX_REG()`/`MUX_VALUE()`, `SOC_VALUE_ENUM_WIDE*` helpers, `MUX_ENUM_CTRL_DECL*` families, and the `WIDGETS`, `TX_WIDGETS`, and `DAI` generator macros.
- Dependencies/integration: The `.c` file relies on these macros to emit hundreds of mux controls and DAPM endpoints without hand-writing each one. `struct tegra_ahub_soc_data` supplies the per-SoC masks and register-part count that `tegra_ahub_get/put_value_enum()` use at runtime.
- ABI/binary relevance: The mux value encoding (`1 + bit + npart*32`) is the wire format between the enum tables and the register-part logic; changing it would break all route tables.
- Study notes: `mask[TEGRA_XBAR_UPDATE_MAX_REG]` is sized to the Tegra264 maximum, so smaller SoCs simply populate the leading entries and set `reg_count` accordingly.
