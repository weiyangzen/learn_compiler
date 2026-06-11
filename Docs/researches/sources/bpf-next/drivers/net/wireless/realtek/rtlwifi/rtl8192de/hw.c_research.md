# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/hw.c

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/hw.c`
Purpose: main PCIe hardware bring-up/tear-down and runtime HW-control layer: DBI access, LLT setup, MAC init, firmware+PHY init sequencing, media-status changes, interrupt control, beacon setup, suspend/resume, and power-off.

Important symbols/configuration: `rtl92de_hw_init()` is the top-level initialization sequence; `_rtl92de_init_mac()` and `_rtl92de_hw_configure()` do most register programming; `_rtl92de_llt_table_init()` sets packet-buffer topology. Variant-specific `rtl92de_set_hw_reg()` overrides ACM, RCR, join-BSS report, TSF correction, interrupt migration, and TX interrupt gating. `rtl92de_card_disable()` and `_rtl92de_poweroff_adapter()` implement shutdown.

Dependencies/integration: layers on shared `rtl8192d` firmware, DM, PHY, RF, EEPROM, and key-management helpers. Owns PCI ring addresses and interrupt masks via `rtl_pci`, then delegates generic work to `hw_common.c`.

Risks/study notes: initialization order is strict: power-on, MAC, firmware, MAC/BB/RF config, security, txpower, DM, calibration. Many hardware magic values are written directly; tracing a runtime symptom usually requires pairing this file with `reg.h` and shared PHY helpers.
