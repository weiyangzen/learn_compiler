# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/debugfs.c

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/debugfs.c`
Purpose: extensive debugfs surface for runtime tuning, diagnostics, firmware logging, queue introspection, txpower inspection/override, SER testing, and per-station debugging.

Important symbols/configuration: debugfs attributes for implicit TXBF, radar trigger, MURU debug/stats, system recovery injection/reporting, firmware WM/WA log control, relay-backed binary fwlog, firmware utilization, hardware queue dumps, xmit queues, rate/path txpower views and setters, TWT stats, RF register access, and per-station fixed-rate control/hw queue views. `mt7915_init_debugfs()` registers the tree; `mt7915_debugfs_rx_fw_monitor()` and `mt7915_debugfs_rx_log()` feed relay logs.

Dependencies: Linux debugfs, relayfs, seq_file, mac80211 station iteration, MCU helpers (`mt7915_mcu_*`), and EEPROM capability queries for radar background.

Integration role: primary operator/diagnostic interface layered on top of normal driver behavior; also used to exercise SER and firmware logging paths.

Risks: many write knobs directly change firmware/hardware state; `sys_recovery` can trigger resets or firmware assert; txpower setter parses user input into a firmware request and updates `txpower_cur`, so invalid or partial values can skew runtime behavior.

Study notes: this file is a good map of observability/control features exposed by the driver; the txpower and SER paths reveal firmware control interfaces not obvious elsewhere.
