# Research: sources/bpf-next/drivers/staging/media/deprecated/atmel/Kconfig

Source group: `group-003333-17a39a797ab7`
Grouped report: `Docs/researches/groups/group-003333-17a39a797ab7_research.md`

## `sources/bpf-next/drivers/staging/media/deprecated/atmel/Kconfig`
Kconfig entries for deprecated Atmel/Microchip ISC/XISC platform drivers plus a hidden shared base symbol. The important configuration split is `VIDEO_ATMEL_ISC`, `VIDEO_ATMEL_XISC`, and `VIDEO_ATMEL_ISC_BASE`, with shared dependencies on V4L platform/media infrastructure and an explicit deprecation/removal notice. Integration role is build gating only; study note is that both concrete drivers select the common base.
