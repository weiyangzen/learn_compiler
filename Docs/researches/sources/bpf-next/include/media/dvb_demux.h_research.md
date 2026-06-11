# Research: sources/bpf-next/include/media/dvb_demux.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/dvb_demux.h`
Purpose: in-kernel DVB demux implementation API layered on generic `demux.h`. Important symbols: `struct dvb_demux_filter`, `struct dvb_demux_feed`, `struct dvb_demux`, init/release APIs, and software filtering entry points (`dvb_dmx_swfilter*`). Dependencies: uses generic demux types/callbacks and adds internal state, feed/filter arrays, continuity tracking, and frontend lists. Risks/study notes: packet alignment variants (`188`, `204`, raw) and continuity/CRC hooks are easy places for subtle bugs; state machines here must stay synchronized with the generic demux API.
