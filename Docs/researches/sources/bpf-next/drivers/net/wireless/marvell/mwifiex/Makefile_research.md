# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/Makefile

Source group: `group-002826-c0e05dbf3392`
Grouped report: `Docs/researches/groups/group-002826-c0e05dbf3392_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/Makefile`
- Purpose: object composition for the `mwifiex` core and per-bus modules.
- Important symbols/config: `mwifiex-y` includes the main stack plus the visible 11n/11ac/11h files; transport modules are `mwifiex_sdio-y`, `mwifiex_pcie-y`, and `mwifiex_usb-y`. `obj-$(CONFIG_MWIFIEX*)` ties objects to Kconfig symbols.
- Dependencies: the core object aggregates protocol support, scan/join, STA/UAP command/event paths, cfg80211 hooks, and optional `debugfs.o` under `CONFIG_DEBUG_FS`.
- Integration role: shows that the visible files are part of the shared core, not transport-specific code. PCIe additionally builds `pcie_quirks.o`.
- Risks/study notes: `ccflags-y += -D__CHECK_ENDIAN` means sparse/endian annotations matter during builds; the packed and `__leXX` structures in the protocol files are intended to be checked. The object order also hints at layering: core protocol helpers are compiled before scan/join/STA/UAP flows that consume them.
