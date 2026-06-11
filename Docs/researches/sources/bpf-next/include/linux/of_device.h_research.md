# Research: sources/bpf-next/include/linux/of_device.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/of_device.h`
- Device/driver matching and generic device-tree-to-`struct device` helpers. It covers modalias generation, uevent population, DMA setup, and device bus-id creation.
- Important symbols/config: `of_match_device()`, `of_driver_match_device()`, `of_device_modalias()`, `of_device_uevent[_modalias]()`, `of_dma_configure_id()`, and `of_device_make_bus_id()`. Entire real surface is behind `CONFIG_OF`.
- Dependencies/integration: depends on `struct device`, `struct device_driver`, uevent envs, and DT match tables; commonly used in bus code and probe paths.
- Risks/study notes: the non-DT stubs often return success-like `0` for DMA configure and bus-id helpers, so upstream callers rely on higher-level config knowledge rather than strong runtime failures.
