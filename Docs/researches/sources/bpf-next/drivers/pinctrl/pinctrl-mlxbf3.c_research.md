# Research: sources/bpf-next/drivers/pinctrl/pinctrl-mlxbf3.c

Source group: `group-003020-1b65ca7d3580`
Grouped report: `Docs/researches/groups/group-003020-1b65ca7d3580_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-mlxbf3.c`
- Purpose: NVIDIA BlueField-3 pinctrl driver that switches pins between default hardware control and software-controlled GPIO mode through firmware-control set/clear registers.
- Important symbols/config: 56 pin descriptors, two FW-control register pairs split across pins 0-31 and 32-55, GPIO range mapping macros, dummy single-pin groups, and two mux functions (`hwfunc`, `gpiofunc`).
- Dependencies/integration: ACPI platform match `MLNXBF34`, four MMIO resources, `devm_pinctrl_register_and_init()` + `pinctrl_enable()`, then `pinctrl_add_gpio_ranges()` to bridge external GPIO numbering.
- Risks/study notes: `mlxbf3_get_group_pins()` returns `*pins = &selector`, which is a pointer to a stack value and looks invalid; `mlxbf3_pmx_get_groups()` returns a one-element group-name array but reports `MLXBF3_MAX_GPIO_PINS` groups, which is internally inconsistent and worth verifying first if this driver misbehaves.
