# Research: sources/bpf-next/include/cxl/event.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/cxl/event.h`
Large CXL event/CPER ABI header defining packed event record formats, media/DRAM/memory-module/sparing records, health info, CPER protocol error structures, RAS capability register snapshots, and workqueue handoff helpers. Integration role is translating firmware/hardware event logs into kernel work items. Risks are high ABI sensitivity: packed layouts must match CXL/UEFI specs exactly, validity-bit semantics differ by record type, and multiple feature blocks are config-gated.
