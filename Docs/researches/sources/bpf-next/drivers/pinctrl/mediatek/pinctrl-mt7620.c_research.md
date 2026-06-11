# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7620.c

Source group: `group-003002-e202e13aaa07`
Grouped report: `Docs/researches/groups/group-003002-e202e13aaa07_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7620.c`
Purpose: MT7620/RT2880-family MIPS pinmux driver using the `pinctrl-mtmips` framework rather than the MediaTek Paris backend.

Important symbols/configuration: a set of `MT7620_GPIO_MODE_*` bit positions and enum values define mux selector fields for UART0/UARTF, NAND/SD, PCIe, watchdog, MDIO, and other shared functions. `mtmips_pmx_func` arrays enumerate alternate functions per group; `mt7620a_pinmux_data[]` assembles them via `GRP`/`GRP_G`. Notable multi-mode groups are `uartf`, `wdt`, `pcie`, and `nd_sd`.

Dependencies: `pinctrl-mtmips.h` provides `FUNC`, `GRP`, `GRP_G`, `mtmips_pinctrl_init`, and the MTMIPS data structures; standard platform/OF/module headers provide driver plumbing.

Integration role: `mt7620_pinctrl_probe()` just passes the group table to `mtmips_pinctrl_init()`. OF matches both `"ralink,mt7620-pinctrl"` and legacy `"ralink,rt2880-pinmux"`.

Risks: several groups multiplex unrelated peripherals through the same mode field, so DT selections are inherently mutually exclusive. The symbolic constants must stay aligned with SoC register documentation because the driver is little more than declarative mux metadata.

Study notes: unlike the MediaTek smartphone SoCs above, this code describes top-level mux choices only; there are no per-pin bias/drive tables in this file.
