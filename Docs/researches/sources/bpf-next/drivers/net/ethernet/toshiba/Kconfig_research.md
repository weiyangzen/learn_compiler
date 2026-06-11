# Research: sources/bpf-next/drivers/net/ethernet/toshiba/Kconfig

Source group: `group-002670-2f57ea5d4b16`
Grouped report: `Docs/researches/groups/group-002670-2f57ea5d4b16_research.md`

## `sources/bpf-next/drivers/net/ethernet/toshiba/Kconfig`
- Purpose: Kconfig menu for Toshiba Ethernet drivers.
- Important symbols/config: `NET_VENDOR_TOSHIBA` gates the submenu; `GELIC_NET` builds the PS3 Ethernet driver and selects `PS3_SYS_MANAGER`; `GELIC_WIRELESS` is an optional bool layered on top of `GELIC_NET && WLAN`; `TC35815` enables the Toshiba TC35815 driver and selects `PHYLIB`.
- Dependencies: vendor menu depends on `PCI && MIPS || PPC_PS3`, which parses as `(PCI && MIPS) || PPC_PS3`; driver entries then add their own narrower dependencies.
- Integration role: supplies the config symbols consumed by the Toshiba `Makefile`.
- Risks: dependency precedence matters here; as written, `NET_VENDOR_TOSHIBA` can appear on `PPC_PS3` even without `PCI`, which may be intentional but is worth remembering when reading menu visibility.
- Study notes: `GELIC_WIRELESS` is not its own module choice; it only controls whether extra wireless objects are linked into the PS3 gelic driver.
