# Research: sources/bpf-next/include/linux/host1x.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/host1x.h`
- Purpose: main public API for NVIDIA Host1x infrastructure: clients, channels, syncpoints, jobs, buffer objects, logical devices, and memory contexts.
- Important symbols: class enum, BO cache and BO ops/types (`host1x_bo`, `host1x_bo_mapping`, cache helpers), client ops and `struct host1x_client`, syncpoint APIs, channel APIs, `struct host1x_job` and relocation model, logical driver/device registration (`host1x_driver`, `host1x_device`), client registration helpers, and optional IOMMU-backed `host1x_memory_context`.
- Dependencies/integration: ties together device model, DMA fences, DMA-buf attachments, IOMMU groups, Host1x scheduler/syncpoint engine, and per-client buffer-object caching.
- Risks: job submission involves multiple lifetime domains: pinned BO mappings, syncpoints/fences, copied gather buffers, optional memory contexts, and timeout recovery. Cache entries are explicitly not auto-evicted, so caller release discipline matters.
- Study notes: the architecture is layered: client registration -> resource acquisition (channel/syncpoints) -> BO pinning -> job submission -> fence completion. `host1x_job` is the core execution contract.
