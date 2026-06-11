# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/debugfs.c

Source group: `group-002834-8edc24685cab`
Grouped report: `Docs/researches/groups/group-002834-8edc24685cab_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/debugfs.c`
Purpose: debugfs control/inspection surface for MT7615-family devices, exposing register access, runtime PM, SCS, DBDC, queue stats, RF register access, beacon MAC tables, firmware logging, and test hooks.

Important symbols/configuration:
- Simple register accessors: `mt7615_reg_get/set`, `mt7615_rf_reg_get/set`.
- Feature toggles: `scs`, `dbdc`, `fw_debug`, `runtime-pm`, `idle-timeout`, `chip_config`, `reset_test`.
- Read-only diagnostics: `ampdu_stat`, `radio`, `xmit-queues`, `acq`, `runtime_pm_stats`, `sched-quota`.
- `ext_mac_addr` implements custom read/write logic for MUAR table manipulation.

Dependencies:
- Heavy use of mt76/mt7615 helpers: mutex wrappers, MCU init waits, PM helpers, queue structures, RF accessors, device-type predicates.
- Linux debugfs and seq_file APIs.

Integration role:
- Bridges runtime state from MAC/MCU/PM subsystems to userspace debugging.
- `mt7615_init_debugfs()` conditionally tailors entries by chip (`is_mt7615`, `is_mt7663`) and transport (`mt76_is_sdio`).

Risks:
- Debugfs writes can trigger live hardware reconfiguration without much validation beyond basic checks.
- `reset_test` intentionally injects a raw skb into TX queue to exercise recovery paths.
- `ext_mac_addr_write` manipulates MUAR mode and hardware tables directly; malformed input or concurrent usage can surprise normal operation.

Study notes:
- Good entry point for understanding which internal states the driver authors consider operationally important.
- PM behavior is especially visible here via `runtime-pm`, timeout control, and accumulated awake/doze stats.
