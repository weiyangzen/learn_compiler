# Research: sources/bpf-next/drivers/rapidio/devices/Kconfig

Source group: `group-003118-c44f191772e2`
Grouped report: `Docs/researches/groups/group-003118-c44f191772e2_research.md`

## `sources/bpf-next/drivers/rapidio/devices/Kconfig`
- Purpose: device-driver-specific RapidIO Kconfig entries.
- Important symbols/config: `RAPIDIO_TSI721` tristate enables the IDT Tsi721 PCIe-to-SRIO controller driver.
- Dependencies/integration: requires both `RAPIDIO` and `PCIEPORTBUS`; default is off.
- Risks/study notes: this file is intentionally narrow; most optional functionality for Tsi721 is controlled indirectly by top-level `RAPIDIO_DMA_ENGINE` and `RAPIDIO_MPORT_CDEV`.
