# Research: sources/bpf-next/drivers/watchdog/alim1535_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/alim1535_wdt.c`
- Purpose: legacy PCI-config-space watchdog driver for the ALi M1535/7101 PMU combination.
- Important symbols/config: module params `timeout`, `nowayout`; internal `ali_timeout_bits` encodes sub-minute, minute, or five-minute granularity into PCI config register `0xCC`. `ali_lock` serializes hardware access.
- Hardware operations: `ali_start` sets count bits plus reset enable bit 25, `ali_stop` clears both, `ali_settimer` maps seconds into the chipset’s compressed encoding.
- Dependencies/integration: not a `pci_driver`; instead it manually scans PCI IDs in `ali_find_watchdog`, enables the PMU device, then exposes `/dev/watchdog` via miscdevice and stops the watchdog on reboot/halt via notifier.
- Risks: manual PCI discovery means ownership is outside normal driver binding. Timeout encoding is coarse and truncated for larger values. Restarting/pinging is implemented as a full reprogram, not a dedicated reload register.
- Study notes: this file shows an older pattern where `MODULE_DEVICE_TABLE(pci, ...)` exists only for modalias export, not for active PCI driver registration.
