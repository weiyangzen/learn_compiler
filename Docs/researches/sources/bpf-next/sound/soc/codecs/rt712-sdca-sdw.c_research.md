# Research: sources/bpf-next/sound/soc/codecs/rt712-sdca-sdw.c

Source group: `group-004317-c8dc029309a5`
Grouped report: `Docs/researches/groups/group-004317-c8dc029309a5_research.md`

## `sources/bpf-next/sound/soc/codecs/rt712-sdca-sdw.c`
SoundWire/SDCA transport layer for RT712 full-function devices: it defines readable/volatile windows for normal and MBQ regmaps, slave property discovery, attach/update handling, SDCA interrupt processing, PM suspend/resume, and probe/remove glue into `rt712_sdca_init()`. Integration is tighter than RT711 because the interrupt callback reads and clears `SCP_SDCA_INT1/2`, preserves pending HID/button state across canceled work, re-enables masks on reattach, and hands device-specific initialization off to `rt712-sdca.c`. Risks are high complexity in `rt712_sdca_interrupt_callback()`, mutation of `slave->prop.lane_control_support` later from the codec file rather than here, and broad regcache sync on resume that assumes defaults and runtime state stay coherent.
