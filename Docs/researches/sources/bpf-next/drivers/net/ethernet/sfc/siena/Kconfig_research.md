# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/Kconfig

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/Kconfig`
- Purpose: kernel build-time feature switches for the Siena (`sfc-siena`) driver family.
- Important configuration: `SFC_SIENA` main tristate; optional `SFC_SIENA_MTD`, `SFC_SIENA_MCDI_MON`, `SFC_SIENA_SRIOV`, `SFC_SIENA_MCDI_LOGGING`.
- Dependencies: requires `PCI` and `PTP_1588_CLOCK`; optional blocks depend on `MTD`, `HWMON`, `PCI_IOV`; selects `MDIO` and `CRC32`.
- Integration role: gates which objects and code paths are compiled, especially MTD exposure, SR-IOV support, sensor exposure, and sysfs-controlled MCDI tracing.
- Risks/study notes: mixed built-in/module constraints (`!(SFC_SIENA=y && MTD=m)` style) matter for linkability; review these first when features appear “missing” at runtime.
