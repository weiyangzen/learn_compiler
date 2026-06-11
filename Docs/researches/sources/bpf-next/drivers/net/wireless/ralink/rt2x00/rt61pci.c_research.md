# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt61pci.c

Source group: `group-002852-9f3898eb15a0`
Grouped report: `Docs/researches/groups/group-002852-9f3898eb15a0_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt61pci.c`
- Purpose: full device driver for RT2561/RT2561s/RT2661 PCI hardware, built on the rt2x00 framework. It implements register access, EEPROM/firmware init, RF/BBP programming, queue/interrupt handling, rate/power/antenna config, crypto hooks, RX/TX descriptor translation, and module registration.
- Important symbols: indirect-access helpers `rt61pci_bbp_read/write()`, `rt61pci_rf_write()`, `rt61pci_mcu_request()`, and EEPROM register callbacks. Runtime control is centered on `rt61pci_config*()`, `rt61pci_set_device_state()`, queue hooks (`start/kick/stop`, descriptor writers, beacon handlers), RX/TX completion (`rt61pci_fill_rxdone()`, `rt61pci_txdone()`), and interrupt/tasklet handlers. Probe/setup is split across EEPROM validation/init, firmware check/load, queue/register/BBP init, HW mode probing, and the `rt61pci_ops`/`rt61pci_mac80211_ops` tables.
- Dependencies: generic rt2x00 core, MMIO transport, PCI wrapper, EEPROM 93cx6 helpers, mac80211, and many chip-specific register/EEPROM macros from `rt61pci.h` and related headers not shown here.
- Integration role: this file is the concrete implementation plugged into the generic layers from the other files. It supplies nearly every `rt2x00lib_ops` callback and the device’s `ieee80211_ops`.
- Risks: the driver relies on many hardware-specific magic values, busy waits, and ordered register sequences, so small changes can break bring-up. Shared-key hardware crypto is deliberately disabled; only pairwise keys are programmed, and IV generation is delegated in a nonstandard way (`GENERATE_IV` plus descriptor-provided IV). Firmware loading is rigid: exactly 8192 bytes with a CRC-ITU-T trailer. TX status recovery can detect missed FIFO reports and degrades them to unknown/failure, which is robust but lossy.
- Study notes: the file is easiest to understand by layers: transport/register access, config/tuning, queue/descriptor mechanics, interrupt flow, then probe/setup. The ops tables near the end are the roadmap for which functions matter to the wider framework.
