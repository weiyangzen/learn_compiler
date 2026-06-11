# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/Makefile

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/Makefile`
- Purpose: build recipe for the DVM opmode module.
- Important symbols/configuration: `iwldvm-objs` lists the DVM implementation units: bring-up, rate scaling, mac80211 hooks, ucode, TX/RX, EEPROM, calibration, thermal throttling, power, scan, RXON, and devices; optional `led.o` and `debugfs.o` are gated by `CONFIG_IWLWIFI_LEDS` and `CONFIG_IWLWIFI_DEBUGFS`.
- Dependencies/integration: `obj-$(CONFIG_IWLDVM) += iwldvm.o` makes this a separately built opmode under the shared `iwlwifi` core; `ccflags-y += -I $(src)/../` exposes parent include paths.
- Risks/study notes: this file cleanly shows DVM’s subsystem decomposition and the feature split between mandatory runtime logic and optional observability/UI pieces. For code study, it is a practical map of where legacy behavior likely lives next.
