# Research: sources/bpf-next/drivers/dma/dmaengine.c

Source group: `group-001260-c0a3cf1e91d6`
Grouped report: `Docs/researches/groups/group-001260-c0a3cf1e91d6_research.md`

## `sources/bpf-next/drivers/dma/dmaengine.c`
- Purpose: Core DMAengine subsystem implementation: device/channel registration, sysfs/debugfs exposure, channel allocation APIs, dependency handling, managed helpers, and unmap metadata pools.
- Key symbols/config: global registries are `dma_device_list`, `dma_list_mutex`, and `dma_ida`; channel balancing uses per-CPU `channel_table[]` and `dmaengine_ref_count`; registration paths are `dma_async_device_register()/unregister()` and the devm wrappers; client-facing selection flows through `dma_request_chan*()`, `dma_get_slave_channel()`, `of_dma`/ACPI helpers, and optional router cleanup on release.
- Dependencies/integration/risk: this file is the integration hub every low-level driver plugs into; it owns channel sysfs devices, debugfs summaries, public/private channel accounting, and descriptor unmap pools used by async RAID paths; study risks center on lifetime rules (`client_count`, `privatecnt`, krefs, module refs), rebalance behavior under dynamic registration/unregistration, and the fact that many correctness guarantees depend on drivers providing the required prep/status/issue callbacks consistently.
