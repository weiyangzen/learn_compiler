# Research: sources/bpf-next/drivers/gnss/Kconfig

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/gnss/Kconfig`
Purpose: Kconfig menu for the GNSS subsystem and its transport-specific drivers.

Important symbols/configuration: `menuconfig GNSS` enables the core. Serial helpers are split into hidden `GNSS_SERIAL` and concrete `GNSS_MTK_SERIAL`, `GNSS_SIRF_SERIAL`, `GNSS_UBX_SERIAL` on `SERIAL_DEV_BUS`; `GNSS_USB` depends on `USB`.

Dependencies/integration: the selected transport modules build against the GNSS core in `drivers/gnss/core.c`, with serial subdrivers also depending on the generic serial layer in `serial.c`.

Risks/study notes: protocol type and power-management differences are entirely in code; Kconfig mostly gates transport families.
