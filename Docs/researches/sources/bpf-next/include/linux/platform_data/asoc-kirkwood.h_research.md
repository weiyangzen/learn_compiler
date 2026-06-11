# Research: sources/bpf-next/include/linux/platform_data/asoc-kirkwood.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/asoc-kirkwood.h`
Very small ASoC platform-data header for Kirkwood audio. `struct kirkwood_asoc_platform_data` contains a single `burst` parameter, presumably tuning DMA or bus burst size. There is no validation context here, so the meaning and legal range must be checked in the driver.
