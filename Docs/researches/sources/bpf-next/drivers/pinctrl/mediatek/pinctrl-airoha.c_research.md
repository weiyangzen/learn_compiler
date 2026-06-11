# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-airoha.c

Source group: `group-003001-ebe4b3ac3547`
Grouped report: `Docs/researches/groups/group-003001-ebe4b3ac3547_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-airoha.c`
- Purpose: full pinctrl/pinmux/pinconf/gpio/IRQ driver for Airoha EN7581 and AN7583, implemented almost entirely as register/data tables plus generic helpers.
- Important symbols: large mux/conf register macro set, `airoha_pinctrl_func_group`, `airoha_pinctrl_conf`, per-SoC pin/group/function tables, GPIO/IRQ callbacks, and `airoha_pinctrl_probe`.
- Dependencies/integration: uses generic pinctrl helpers, `regmap`, a syscon lookup for `"airoha,en7581-chip-scu"`, DT compatibles, and GPIO IRQ domain support.
- Risks/study notes: several table entries deserve scrutiny, notably repeated bit mappings in some conf arrays and `phy4_led1`/`an7583_phy4_led1` using LED map value `2` instead of the expected `3` pattern. Function mux writes are split between `regmap` and `chip_scu`, so board bring-up depends on both address spaces being correct.
