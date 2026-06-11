# Research: sources/bpf-next/include/media/demux.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/demux.h`
Purpose: kernel demux kABI describing TS feeds, section feeds, callbacks, frontends, and generic `dmx_demux` operations. Important symbols: `struct dmx_ts_feed`, `struct dmx_section_feed`, callback typedefs, `struct dmx_frontend`, `enum dmx_demux_caps`, and `struct dmx_demux` op table. Dependencies: DVB userspace ABI types from `<linux/dvb/dmx.h>` plus core kernel list/time/types. Risks/study notes: comments encode many semantic requirements not enforced by types, especially callback buffering contracts, overrun behavior, and feed lifecycle rules; downstream implementations must honor these for compatible behavior.
