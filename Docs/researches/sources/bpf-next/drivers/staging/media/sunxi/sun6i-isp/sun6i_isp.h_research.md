# Research: sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp.h

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp.h`
Core ISP header defining device, table, V4L2 wrapper, variant, and buffer structs plus helper declarations for load-table access and state updates. It is the internal ABI across capture/proc/params units. Study note: the device is organized around shared DMA tables and three major subcomponents: `proc`, `capture`, and `params`.
