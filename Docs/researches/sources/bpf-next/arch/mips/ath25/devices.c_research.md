# Research: sources/bpf-next/arch/mips/ath25/devices.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/ath25/devices.c`
Purpose: shared ATH25 platform-device and serial setup layer.

Important symbols/configuration: global `ath25_board` and `ath25_soc`; static `ath25_wmac[]` platform devices share board config as `platform_data`; `get_system_type()` returns SoC-specific strings; `ath25_serial_setup()` performs `early_serial_setup()` when console support is enabled; `ath25_add_wmac()` fills resources and registers a WMAC device; `ath25_register_devices()`/`ath25_arch_init()` delegate to the active SoC backend.

Dependencies: Linux platform bus and 8250 early console setup, plus both ATH25 SoC backends.

Integration role: common device-registration layer between board-discovery logic and SoC-specific resource selection.

Risks: `ath25_wmac[nr]` indexing assumes callers only use 0 or 1; platform data is shared mutable global state.

Study notes: this file is intentionally thin; real resource decisions come from `ar5312.c` or `ar2315.c`.
