# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dss.h

Source group: `group-001756-cfb12d76b6bf`
Grouped report: `Docs/researches/groups/group-001756-cfb12d76b6bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dss.h`
- Purpose: shared DSS subsystem header for logging helpers, bitfield macros, model/clock/PLL enums, common clock/timing structs, `struct dss_device`, and public prototypes used across DSI/HDMI/DPI/DISPC code.
- Important symbols: `FLD_MASK`/`FLD_VAL`/`FLD_GET`/`FLD_MOD`, `enum dss_clk_source`, `struct dss_pll_clock_info`, `struct dss_pll_hw`, `struct dispc_clock_info`, `struct dss_lcd_mgr_config`, `struct dss_device`, and the function prototypes for DSS/PLL/DISPC services.
- Dependencies: `omapdss.h`, Linux IRQ types, and many subsystem-specific forward declarations.
- Integration role: common contract layer. `dsi.c`, `hdmi4.c`, and `hdmi4_core.c` all depend on these shared types and helper APIs for clocks, PLL programming, manager setup, and debugfs.
- Risks: many helpers are compile-time gated by Kconfig; callers must tolerate no-op inline stubs. Bitfield macros assume valid bit ranges and are used pervasively, so misuse is hard to detect.
- Study notes: this file is the map of subsystem boundaries. The public APIs reveal which responsibilities stay in DSS core versus per-output drivers.
