# Research: sources/bpf-next/drivers/gpu/host1x/dev.h

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/dev.h`
Defines the main host1x object model and operation tables: channel, CDMA, pushbuffer, debug, syncpoint, and interrupt backends; `host1x_info`; `host1x`; MMIO helpers; and inline wrappers that dispatch to SoC-specific ops. Dependencies include IOMMU/IOVA, platform/reset, and all local subsystem headers. Integration role: this is the central contract between generic code and templated hardware backends. Study note: understanding `host1x_info` and the inline `host1x_hw_*` wrappers makes the rest of the code much easier to read.
