# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/input_formatter_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/input_formatter_public.h`
Public host control for the input formatter: reset, FIFO blocking mode for simulation races, alignment query, switch/state/bin-copy state capture, and raw register load/store. It depends on opaque formatter state types and `system_local.h` IDs. Important study point is the explicit HW-vs-simulation divergence around blocking mode.
