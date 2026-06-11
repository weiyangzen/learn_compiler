# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm670-lpass-lpi.c

Source group: `group-003031-9eb9f9282a4f`
Grouped report: `Docs/researches/groups/group-003031-9eb9f9282a4f_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm670-lpass-lpi.c`
- Purpose: LPASS LPI pinctrl driver for SDM670.
- Important symbols/config:
  - Exposes DMIC, `i2s1_*`, `mclk0`, PDM, `slimbus_clk`, `comp_rx`, and `lpi_cdc_rst`.
  - `sdm670_lpi_pinctrl_groups[]` uses `LPI_PINGROUP(...)` without explicit offsets; all groups use `LPI_NO_SLEW`.
  - Variant flags only set `LPI_FLAG_SLEW_RATE_SAME_REG`.
- Dependencies: `pinctrl-lpass-lpi.h`, shared LPI probe/remove helpers, DT match `"qcom,sdm670-lpass-lpi-pinctrl"`.
- Integration role: static description layer for LPASS low-power audio pinmuxing on SDM670.
- Risks:
  - Overlapping assignments are dense: e.g. `gpio19` is both `mclk0` and `pdm_sync`, `gpio29` is both `dmic2_data` and `lpi_cdc_rst`.
  - This driver assumes the generic LPI register stride/layout; if SDM670 needs pin-specific offsets, the shared path must already encode that.
- Study notes: compare directly with the SDM660 LPI file; same 32-pin shape, but SDM670 drops predefined offsets and adds `i2s1`/`slimbus_clk`.
