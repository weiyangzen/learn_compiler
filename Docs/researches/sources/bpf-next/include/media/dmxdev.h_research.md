# Research: sources/bpf-next/include/media/dmxdev.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/dmxdev.h`
Purpose: userspace-facing demux device helper layer built on top of `dmx_demux`, including filter state, ringbuffers, and optional VB2 streaming. Important symbols: `enum dmxdev_type`, `enum dmxdev_state`, `struct dmxdev_filter`, `struct dmxdev`, `dvb_dmxdev_init`, `dvb_dmxdev_release`. Dependencies: combines DVB demux core, DVB ringbuffer, DVB VB2 support, and DVB device registration. Risks/study notes: the type/state unions make filter ownership mode-dependent, so misuse of `feed`/`params` arms is a common hazard; mmap/VB2 capability also changes behavior materially.
