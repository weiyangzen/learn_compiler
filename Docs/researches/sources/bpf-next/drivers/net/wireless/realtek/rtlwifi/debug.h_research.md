# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/debug.h

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/debug.h`
- Purpose: debug constants and conditional logging/debugfs API.
- Important symbols/configuration: log levels `DBG_WARNING`..`DBG_TRACE`; component bitmasks `COMP_*`; print/debug module masks; `rtl_dbg`, `RTPRINT`, `RT_PRINT_DATA` macros with no-op inline fallbacks when debug is disabled.
- Dependencies: `BIT()`/`BIT_ULL()` macros and `CONFIG_RTLWIFI_DEBUG`.
- Integration role: common tracing vocabulary used throughout rtlwifi.
- Risks: component-bit reuse (`COMP_EASY_CONCURRENT` aliases `COMP_USB`) means logs are intentionally multiplexed.
- Study notes: most runtime filtering is driven by `rtlpriv->cfg->mod_params->debug_mask` and `debug_level`.
