# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/Kconfig

Source group: `group-002826-c0e05dbf3392`
Grouped report: `Docs/researches/groups/group-002826-c0e05dbf3392_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/Kconfig`
- Purpose: build-time configuration for the `mwifiex` core and transport-specific modules.
- Important symbols/config: `CONFIG_MWIFIEX` core tristate, plus `MWIFIEX_SDIO`, `MWIFIEX_PCIE`, and `MWIFIEX_USB` transport variants with bus dependencies.
- Dependencies: core depends on `CFG80211`; SDIO depends on `MMC`, PCIe on `PCI`, USB on `USB`. SDIO/PCIe select `FW_LOADER` and `WANT_DEV_COREDUMP`; USB selects `FW_LOADER`.
- Integration role: splits the driver into a reusable core module and separate bus frontends.
- Risks/study notes: only SDIO and PCIe select devcoredump support in the visible config. Module names exposed to userspace are documented here: `mwifiex`, `mwifiex_sdio`, `mwifiex_pcie`, `mwifiex_usb`.
