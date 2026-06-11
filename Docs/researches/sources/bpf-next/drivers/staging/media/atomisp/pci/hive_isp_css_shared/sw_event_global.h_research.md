# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_shared/sw_event_global.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_shared/sw_event_global.h`
Defines software-event ABI shared across subsystems: `MAX_NR_OF_PAYLOADS_PER_SW_EVENT`, `enum ia_css_psys_sw_event`, and `enum ia_css_isys_sw_event`. These enums encode host↔SP/ISYS protocol events like buffer enqueue/dequeue and stream start/stop. Risk: enum ordering is protocol-visible and should remain stable.
