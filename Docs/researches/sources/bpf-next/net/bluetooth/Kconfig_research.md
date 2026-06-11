# Research: sources/bpf-next/net/bluetooth/Kconfig

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/Kconfig`
- Purpose: Top-level Bluetooth subsystem configuration menu.
- Important symbols/configuration: `BT`, `BT_BREDR`, `BT_LE`, `BT_6LOWPAN`, `BT_DEBUGFS`, `BT_SELFTEST`, `BT_MSFTEXT`, `BT_AOSPEXT`, plus subdirectory `source` inclusions.
- Dependencies: Depends on kernel config symbols such as `RFKILL`, `LEDS_CLASS`, `DEBUG_FS`, `6LOWPAN`.
- Integration role: Governs which Bluetooth components compile and which crypto/utility symbols are selected. `BT_6LOWPAN` directly controls inclusion of `6lowpan.c`.
- Risks: Feature availability changes substantially with config; code readers must track `IS_ENABLED` and `#ifdef` paths elsewhere.
- Study notes: `BT_6LOWPAN` requires both `BT_LE` and global `6LOWPAN`, so the network driver is not purely Bluetooth-local.
