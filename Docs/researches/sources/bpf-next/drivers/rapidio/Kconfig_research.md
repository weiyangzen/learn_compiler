# Research: sources/bpf-next/drivers/rapidio/Kconfig

Source group: `group-003118-c44f191772e2`
Grouped report: `Docs/researches/groups/group-003118-c44f191772e2_research.md`

## `sources/bpf-next/drivers/rapidio/Kconfig`
- Purpose: top-level Kconfig entry for the RapidIO subsystem and its optional features.
- Important symbols/config: `RAPIDIO` main tristate gate; options for discovery timeout, RX/TX port enabling, DMA engine support, debug logging, basic enumeration, channelized messaging, and `/dev` mport exposure.
- Dependencies/integration: `RAPIDIO` depends on `HAVE_RAPIDIO || PCI`; `RAPIDIO_DMA_ENGINE` additionally depends on `DMADEVICES` and selects `DMA_ENGINE`; pulls in subordinate configs from `drivers/rapidio/devices` and `drivers/rapidio/switches`.
- Risks/study notes: config choices materially change userspace/API surface and transport behavior; `RAPIDIO_ENABLE_RX_TX_PORTS` is notable because help text says the spec-recommended default is disabled.
