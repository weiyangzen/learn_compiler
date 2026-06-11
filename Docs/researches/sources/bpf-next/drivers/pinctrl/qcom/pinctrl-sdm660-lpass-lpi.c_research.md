# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm660-lpass-lpi.c

Source group: `group-003031-9eb9f9282a4f`
Grouped report: `Docs/researches/groups/group-003031-9eb9f9282a4f_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm660-lpass-lpi.c`
- Purpose: LPASS LPI pinctrl driver for SDM660 audio pins; the file explicitly warns it is based on limited downstream information.
- Important symbols/config:
  - Functions are limited to comparator receive, DMIC, `mclk0`, and PDM-related signals.
  - `sdm660_lpi_pinctrl_groups[]` uses `LPI_PINGROUP_OFFSET(...)` with explicit per-pin register offsets, unlike newer LPI drivers that lean on default sequencing.
  - Variant flags: `LPI_FLAG_SLEW_RATE_SAME_REG | LPI_FLAG_USE_PREDEFINED_PIN_OFFSET`.
- Dependencies: `pinctrl-lpass-lpi.h`, Linux pinctrl/platform core, `lpi_pinctrl_probe/remove`.
- Integration role: provides DT data for `"qcom,sdm660-lpass-lpi-pinctrl"` and relies on the shared LPI implementation for runtime behavior.
- Risks:
  - The top-of-file warning is the main research signal: mux/register layout may be incomplete or wrong relative to hardware.
  - Hard-coded irregular offsets (`0x0000` through `0xb010`) are brittle and likely copied from downstream register knowledge.
  - Many pins are declared with no alternate function data, so coverage may be partial.
- Study notes: validate this file against the shared `LPI_FLAG_USE_PREDEFINED_PIN_OFFSET` path first; compare its signal set and offsets with the SDM670 LPI driver for patterns and divergences.
