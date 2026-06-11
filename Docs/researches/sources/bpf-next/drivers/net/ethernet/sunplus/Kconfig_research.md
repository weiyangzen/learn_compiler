# Research: sources/bpf-next/drivers/net/ethernet/sunplus/Kconfig

Source group: `group-002662-d4a599285c78`
Grouped report: `Docs/researches/groups/group-002662-d4a599285c78_research.md`

## `sources/bpf-next/drivers/net/ethernet/sunplus/Kconfig`
- Kconfig entry point for Sunplus Ethernet drivers.
- Important symbols: `NET_VENDOR_SUNPLUS` vendor menu and `SP7021_EMAC` driver option.
- Dependencies/configuration: vendor menu depends on `ARCH_SUNPLUS || COMPILE_TEST`; `SP7021_EMAC` depends on `SOC_SP7021 || COMPILE_TEST` and selects `PHYLIB`.
- Integration role: controls whether the Sunplus driver objects in the sibling `Makefile` participate in the build; help text states the driver exposes two netdevice interfaces and the module name is `sp7021_emac`.
- Study note: this is minimal configuration glue only; there are no tunables beyond enable/module state.
