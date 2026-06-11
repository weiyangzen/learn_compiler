# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_hwmon.h

Source group: `group-002414-c0f6414ac788`
Grouped report: `Docs/researches/groups/group-002414-c0f6414ac788_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_hwmon.h`
- Purpose: conditional interface for hwmon support.
- Important symbols/config: `bnxt_hwmon_notify_event()`, `bnxt_hwmon_uninit()`, `bnxt_hwmon_init()`, with stubbed no-op inline versions when `CONFIG_BNXT_HWMON` is disabled.
- Dependencies: compile-time Kconfig gate only; relies on `struct bnxt`.
- Integration role: keeps callers simple by eliminating `#ifdef` noise in the rest of the driver.
- Risks: none substantial; stubs intentionally discard functionality when the feature is off.
- Study notes: confirms hwmon is optional and can be ignored when tracing non-thermal paths.
