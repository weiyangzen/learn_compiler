# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtmips.c

Source group: `group-003010-a1f28c6d539e`
Grouped report: `Docs/researches/groups/group-003010-a1f28c6d539e_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtmips.c`
- Purpose: generic pinctrl/pinmux implementation for MediaTek/Ralink MIPS SoCs that use simple GPIO mode registers in the system controller rather than per-pin register blocks.
- Important symbols: `struct mtmips_priv`, `mtmips_pctrl_ops`, `mtmips_pmx_group_ops`, `mtmips_pinctrl_index()`, `mtmips_pinctrl_pins()`, `mtmips_pinctrl_init()`, `SYSC_REG_GPIO_MODE`, `SYSC_REG_GPIO_MODE2`.
- Dependencies: kernel pinctrl core APIs, `rt_sysc_r32()/rt_sysc_w32()` from the Ralink arch headers, and SoC-specific tables of `struct mtmips_pmx_group` supplied by per-SoC drivers.
- Integration role: builds pin groups/functions from static SoC tables, synthesizes `ioN` pin names, tracks which pins are currently safe for GPIO, and registers a pinctrl device for `rt2880`/`rt305x`/`rt3883` class drivers.
- Risks: `mtmips_pmx_group_enable()` refuses “double use” only via an error log and still returns success, so callers do not get a hard failure. There is no disable path or conflict resolution once a group is enabled. `mtmips_pmx_func_name()` has no selector bounds check. The file also reuses a static global `mtmips_pctrl_desc`, which is fine for single-instance assumptions but is not strongly instance-isolated.
- Study notes: function `0` is treated specially as GPIO. Group pin lists come from `func[0]`, while non-GPIO mux values come from the selected function entry. This driver assumes contiguous pin ranges per function and derives pin arrays from `pin_first + pin_count`.
