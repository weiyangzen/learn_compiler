# Research: sources/bpf-next/drivers/regulator/wm831x-isink.c

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/regulator/wm831x-isink.c`
- Purpose: current-sink regulator driver for WM831x, modeling each sink as a regulator-current provider with overcurrent IRQ notification.
- Key symbols/config: enable is two-stage (`WM831X_CS1_ENA` then `WM831X_CS1_DRIVE`); current limits come from `wm831x_isinkv_values` via regmap `csel_reg/csel_mask`; probe registers one `wm831x-isink` platform driver instance per sink.
- Integration, risks, study notes: depends on WM831x parent regmap/IRQ helpers, per-sink IORESOURCE_REG mapping, and platform-provided init data; visible bug risk mirrors the DCDC file: `int id = pdev->id % ARRAY_SIZE(pdata->isink);` is evaluated before `pdata == NULL` is rejected.
