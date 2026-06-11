# Research: sources/bpf-next/drivers/regulator/lm363x-regulator.c

Source group: `group-003125-7b0f05bc91fd`
Grouped report: `Docs/researches/groups/group-003125-7b0f05bc91fd_research.md`

## `sources/bpf-next/drivers/regulator/lm363x-regulator.c`
TI LM3631/LM3632/LM36274 regulator driver built around one shared descriptor table indexed by platform `pdev->id`. Main logic covers dynamic enable-time calculation from chip registers, optional external-enable GPIO handoff to the regulator core, and chip-specific `lm363x_regulator_set_ext_en()` updates when LDOs are pin-controlled. It depends on the parent `ti_lmu` MFD regmap and on register definitions from the LMU headers; integration is one child platform device per regulator ID. Risks: descriptor selection is purely by platform ID, so wrong child numbering breaks everything; GPIO lifecycle intentionally bypasses devm because the regulator core owns it later; and error handling is mostly local, with no validation that `pdev->id` fits the descriptor array.
