# Research: sources/bpf-next/drivers/net/ethernet/wangxun/Kconfig

Source group: `group-002672-f05646bebfab`
Grouped report: `Docs/researches/groups/group-002672-f05646bebfab_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/Kconfig`
- Purpose: Kconfig menu for Wangxun Ethernet drivers and their shared library.
- Important symbols: internal/common `LIBWX`; physical-function drivers `NGBE` and `TXGBE`; virtual-function drivers `TXGBEVF` and `NGBEVF`.
- Dependencies/selects: `LIBWX` depends on `PTP_1588_CLOCK_OPTIONAL` and selects `PAGE_POOL`, `DIMLIB`, `PHYLINK`; `TXGBE` adds substantial infra requirements (`COMMON_CLK`, `I2C_DESIGNWARE_PLATFORM`, `REGMAP`, `SFP`, GPIO, `PCS_XPCS`, optional `HWMON` built-in); VF drivers require PCI MSI/MSI-X style support and reuse `LIBWX`.
- Integration role: establishes that Wangxun drivers are organized around a reusable common library rather than standalone per-driver implementations.
- Study notes: help text points to documentation files and distinguishes PF vs VF products; the visible build files do not show source internals, only composition.
