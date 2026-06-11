# Research: sources/bpf-next/drivers/usb/c67x00/c67x00-hcd.h

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/usb/c67x00/c67x00-hcd.h`
- Purpose: HCD-private definitions for C67X00 host mode, especially scheduling/bandwidth policy and controller-private state layout.
- Important symbols: frame-budget constants `TOTAL_FRAME_BW`, `DEFAULT_EOT`, `MAX_FRAME_BW_STD`, `MAX_FRAME_BW_ISO`; `struct c67x00_hcd`; scheduler prototypes such as `c67x00_sched_kick()`.
- Dependencies/integration: used by both common HCD code and scheduler implementation; embeds HCD-private state under `usb_hcd->hcd_priv` and provides conversion helpers.
- Risks/study notes: comments explain the core tradeoff between bulk throughput and isochronous deadline handling; visible state includes separate tracking for total and periodic bandwidth plus controller memory address windows for TD/data buffers.
