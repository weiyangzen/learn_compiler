# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dss.h

Source group: `group-003492-30035d011354`
Grouped report: `Docs/researches/groups/group-003492-30035d011354_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dss.h`
- Purpose: shared internal DSS header defining logging/bitfield helpers, common clock/PLL/display manager data structures, feature/driver interfaces, and cross-module function prototypes.
- Important macros: `DSSDBG/DSSERR/DSSINFO/DSSWARN` for subsystem-tagged logging, and `FLD_MASK/FLD_VAL/FLD_GET/FLD_MOD` for raw register field packing used pervasively across DSS/DSI/HDMI code.
- Key ABI-like structs include `dss_pll_clock_info`, `dss_pll_hw`, `dss_pll`, `dispc_clock_info`, and `dss_lcd_mgr_config`; these are the contracts shared among clock calculators, manager code, and display outputs.
- Declares internal service surfaces: DSS core/runtime, manager compat ops, DISPC controls, PLL helpers, DSI/DPI/SDI/HDMI/VENC driver init hooks, and DT helpers.
- Configuration gating is done with `#ifdef CONFIG_FB_OMAP2_DSS_*`, providing no-op inline fallbacks for optional blocks like DSI, DPI, and SDI.
- Risks: this is a dense dependency hub; changes to enums or struct fields ripple widely across modules, especially clock-source enums and PLL/manager structs.
