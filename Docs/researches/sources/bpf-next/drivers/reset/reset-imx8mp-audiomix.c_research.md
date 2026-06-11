# Research: sources/bpf-next/drivers/reset/reset-imx8mp-audiomix.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-imx8mp-audiomix.c`
Purpose: Auxiliary reset controller for i.MX8MP AudioMix and i.MX8ULP LPAV-style blocks using small register/bit maps.

Important symbols/configuration: `imx8mp_reset_map[]` and `imx8ulp_reset_map[]` define offset, bit mask, and active-low property per line; `imx8mp_audiomix_update()` computes the written value from `assert` and `active_low`. Probe chooses which map to use from auxiliary `driver_data`.

Dependencies/integration: Auxiliary driver; it first tries to reuse the parent’s regmap, otherwise maps parent MMIO and builds a private regmap with an explicit cleanup action.

Risks/study notes: `val = (active_low ^ assert) ? mask : ~mask` relies on `regmap_update_bits()` masking off irrelevant bits; it looks odd but is correct under masked update semantics. The OF node is inherited from the parent auxiliary source.
