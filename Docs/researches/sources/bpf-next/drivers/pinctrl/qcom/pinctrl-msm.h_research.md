# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm.h

Source group: `group-003027-74ce58da5754`
Grouped report: `Docs/researches/groups/group-003027-74ce58da5754_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm.h`
- Shared contract between SoC-specific TLMM description files and the generic backend. It provides function-definition macros and the data structures the backend consumes.
- `MSM_PIN_FUNCTION()` and `MSM_GPIO_PIN_FUNCTION()` are the key convenience macros: they build `struct pinfunction` entries from `fname##_groups` arrays and enum indices. Similar macros exist for APQ/IPQ/QCA variants.
- `struct msm_pingroup` defines the per-group hardware description: pin list, supported mux functions, register offsets, mux/pull/drive/open-drain/output bits, IRQ routing bits, wakeup capability bits, and optional eGPIO metadata. The block comment is effectively the ABI for all Qualcomm TLMM table files.
- `struct msm_pinctrl_soc_data` aggregates the SoC’s pins, functions, groups, GPIO count, tile layout, reserved GPIOs, wakeirq map, pull/keeper quirks, and function-number conventions such as `gpio_func` and `egpio_func`.
- Risks/study notes: the header exposes many implicit defaults, so omitted fields matter; bitfield widths constrain what SoC tables can encode; and the comment on `funcs` says “indices into the groups list”, which reads like a documentation mistake since the backend compares them against function enum values.
