# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/Kconfig

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/Kconfig`
Defines the common `WLCORE` module plus optional SPI and SDIO transport modules. Build dependencies reflect the architecture: family drivers depend on `WLCORE`, while bus adapters depend on both `WLCORE` and the relevant subsystem (`SPI_MASTER`/`MMC`). Study note: `FW_LOADER` is selected centrally because firmware/NVS loading is common-layer behavior.
