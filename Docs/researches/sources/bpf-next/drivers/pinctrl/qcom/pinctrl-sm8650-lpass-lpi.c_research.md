# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8650-lpass-lpi.c

Source group: `group-003034-883995f4ef4e`
Grouped report: `Docs/researches/groups/group-003034-883995f4ef4e_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8650-lpass-lpi.c`
- Purpose: LPASS LPI pinctrl variant for `qcom,sm8650-lpass-lpi-pinctrl`, closely related to the SM8550 LPASS block but with extra QCA SoundWire options and a variant flag.
- Important symbols: same overall structure as the SM8550 LPI file, but `enum lpass_lpi_functions` adds `qca_swr_clk`/`qca_swr_data`; `sm8650_groups` places those alternates on pins 19 and 20.
- Configuration/data model: `sm8650_lpi_data` sets `.flags = LPI_FLAG_SLEW_RATE_SAME_REG`, which is the main visible ABI/configuration change from SM8550; many groups use literal slew value `11`, while DMIC-related pins still use `LPI_NO_SLEW`.
- Dependencies: relies on `pinctrl-lpass-lpi.h` for the variant abstraction, common probe/remove functions, and the meaning of `LPI_FLAG_SLEW_RATE_SAME_REG`.
- Integration role: purely declarative variant registration through the OF match table; no SoC-specific probe logic is present.
- Risks: because the variant differs only in data, subtle copy/paste errors are easy to miss; visible behavioral sensitivity is concentrated in the new flag and the added `qca_swr_*` alternatives sharing pins with `i2s4_*` and `slimbus_*`.
- Study notes: this is best read as a delta against SM8550 LPASS LPI: same pin count, nearly same mux matrix, one extra function pair, and one variant capability flag.
