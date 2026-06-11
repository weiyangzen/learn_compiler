# Research: sources/bpf-next/drivers/media/dvb-core/dvb_demux.c

Source group: `group-002105-8ed98f30cd48`
Grouped report: `Docs/researches/groups/group-002105-8ed98f30cd48_research.md`

## `sources/bpf-next/drivers/media/dvb-core/dvb_demux.c`
Purpose: software DVB demultiplexer core. It allocates feeds/filters, parses MPEG-TS packets and PSI/SI sections, dispatches payloads to callbacks, and exposes the `dmx_demux` kernel API.

Important symbols/configuration:
- Module params: `dvb_demux_tscheck`, `dvb_demux_speedcheck`, `dvb_demux_feed_err_pkts`.
- Feed/filter allocators: `dvb_dmx_filter_alloc()`, `dvb_dmx_feed_alloc()`.
- Packet/section pipeline: `dvb_dmx_swfilter_packet()`, `dvb_dmx_swfilter_payload()`, `dvb_dmx_swfilter_section_packet()`, `dvb_dmx_swfilter_section_copy_dump()`.
- Entry points: `dvb_dmx_swfilter_packets()`, `dvb_dmx_swfilter()`, `dvb_dmx_swfilter_204()`, `dvb_dmx_swfilter_raw()`.
- Feed APIs: TS (`dmx_ts_feed_*`) and section (`dmx_section_feed_*`).
- Init/release: `dvb_dmx_init()`, `dvb_dmx_release()`.

Dependencies:
- `struct dvb_demux`, `struct dvb_demux_feed`, `struct dvb_demux_filter`, `dmx_demux` ABI from `<media/dvb_demux.h>`.
- CRC via `crc32_be`; locking via demux `mutex` and `spinlock`.
- Optional hardware hooks in `struct dvb_demux`: `start_feed`, `stop_feed`, `write_to_decoder`, `check_crc32`, `memcopy`.

Integration role:
- Central packet fanout layer between transport stream input and per-PID consumers.
- Supports TS packet feeds, PSI/SI section feeds, DVR-style full packet taps (`pid == 0x2000`), and memory frontend writes.

Risks:
- Feed list operations are protected, but lifecycle depends on correct state transitions (`FREE`/`ALLOCATED`/`READY`/`GO`).
- Section reassembly intentionally drops suspicious data on discontinuity/PUSI issues; callers relying on lossless capture need to track `buffer_flags`.
- `dvb_dmx_swfilter_packet()` walks the feed list under spinlock and invokes callbacks; callback design must tolerate that context.
- TS continuity/TEI tracking is best-effort and module-param dependent.

Study notes:
- The section reassembly path is the most subtle part; `pusi_seen` suppresses garbage at startup/discontinuity.
- `prepare_secfilters()` precomputes mask/mode combinations to make per-section matching cheap.
- `_dvb_dmx_swfilter()` handles partial packet boundaries and 204-byte packets with sync byte translation.
