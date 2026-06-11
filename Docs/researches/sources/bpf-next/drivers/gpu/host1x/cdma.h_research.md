# Research: sources/bpf-next/drivers/gpu/host1x/cdma.h

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/cdma.h`
Defines the command-DMA data model: `push_buffer`, `buffer_timeout`, `enum cdma_event`, and `struct host1x_cdma`, plus conversion macros and public CDMA entry points. Dependencies are kernel sync primitives, lists/workqueues, and surrounding host1x types. This header is the shared contract between generic submit logic and SoC-specific CDMA backends; study note: `slots_used/free`, `first_get`, `last_pos`, and `timeout` are the fields most important for understanding submission and recovery.
