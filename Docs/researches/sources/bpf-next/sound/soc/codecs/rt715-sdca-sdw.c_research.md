# Research: sources/bpf-next/sound/soc/codecs/rt715-sdca-sdw.c

Source group: `group-004317-c8dc029309a5`
Grouped report: `Docs/researches/groups/group-004317-c8dc029309a5_research.md`

## `sources/bpf-next/sound/soc/codecs/rt715-sdca-sdw.c`
SoundWire transport layer for RT715 SDCA: it only covers register accessibility, regcache setup, slave property parsing, status-based init dispatch, PM resume/suspend, and SDW probe/remove, delegating codec behavior to unseen `rt715_sdca_init()`/`rt715_sdca_io_init()`. Important configuration is the separate SDCA and MBQ regmaps, source-port bitmap `0x50`, 5-second reattach wait, and targeted regcache sync over SDCA status/control ranges plus MBQ windows on resume. Risks are mostly integration-side: no interrupt callback in this file, no explicit unattach reset of `hw_init`, and resume correctness depends on the unseen core driver matching these cache windows.
