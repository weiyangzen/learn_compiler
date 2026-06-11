# Research: sources/bpf-next/drivers/pinctrl/pinctrl-max7360.c

Source group: `group-003020-1b65ca7d3580`
Grouped report: `Docs/researches/groups/group-003020-1b65ca7d3580_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-max7360.c`
- Purpose: pinctrl subdriver for the MAX7360 MFD, exposing 8 ports plus a special rotary-encoder mode on pins 6 and 7.
- Important symbols/config: `max7360_groups[]` includes single-pin groups and the `ROTARY` group; functions are `gpio`, `pwm`, and `rotary`; `max7360_set_mux()` only touches `MAX7360_REG_GPIOCFG` / `MAX7360_GPIO_CFG_RTR_EN`.
- Dependencies/integration: parent MFD `regmap`, parent DT node reuse via `device_set_of_node_from_dev()`, generic pinctrl/pinmux core, platform subdevice `max7360-pinctrl`.
- Risks/study notes: PWM has no distinct hardware programming path here and is treated the same as GPIO; rotary enable is a single shared bit for pins 6/7, so this file models only the mux aspect, not full per-pin mode policy.
