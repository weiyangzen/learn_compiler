# Research: sources/bpf-next/drivers/gpu/host1x/context.h

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/context.h`
Declares the memory-context list wrapper and the exported `host1x_context_device_bus_type`, with `CONFIG_IOMMU_API` stubs when disabled. Integration role is feature-gating context support at compile time. Study note: visible here are only list-level APIs; actual context object layout is elsewhere.
