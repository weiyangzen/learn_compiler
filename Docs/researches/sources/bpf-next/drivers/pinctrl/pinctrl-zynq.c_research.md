# Research: sources/bpf-next/drivers/pinctrl/pinctrl-zynq.c

Source group: `group-003024-102d1a96f76c`
Grouped report: `Docs/researches/groups/group-003024-102d1a96f76c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-zynq.c`
- Purpose: Xilinx Zynq pinctrl/pinmux/pinconf driver over a syscon-backed MIO register block, with static groups/functions and limited custom IO-standard pinconf support.
- Important symbols: `struct zynq_pinctrl`, `struct zynq_pctrl_group`, `struct zynq_pinmux_function`; `zynq_pinmux_set_mux()` writes mux fields per MIO or special SDIO WP/CD registers; `zynq_pinconf_cfg_get/set()` manage pull-up, tristate, slew, IO type, low-power receiver disable.
- Configuration/data model: `zynq_pins[]` exposes MIO0-53 plus four EMIO pseudo-pins for SD card WP/CD; many static group arrays define legal placements for peripherals. `zynq_pmux_functions[]` binds function names to mux values and, for SDIO WP/CD, dedicated selector registers.
- Dependencies: syscon/regmap, generic pinconf DT mapping, local `pinctrl-utils` free helper.
- Integration role: converts DT pinctrl states into syscon writes; no gpiochip in this file, only mux/config management.
- Risks: only pins `< ZYNQ_NUM_MIOS` support config ops, so EMIO pseudo-pins are mux-only. `PIN_CONFIG_POWER_SOURCE` is treated as IO-standard aliasing, which is a driver-specific interpretation. Static tables are dense and correctness-sensitive.
- Study notes: notable split between normal per-pin mux field programming and SDIO card-detect/write-protect selectors, which are handled as “functions” but not via normal pin mux registers.
