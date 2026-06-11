# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_bridge.c

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_bridge.c`
- Purpose: top-level DVB bridge/platform driver that creates adapter, fake I2C bus, demod+tuner children, demux, and TS streaming path from mux to DVB core.
- Key symbols: module params for SNR/lock/tuning/mux behavior, `vidtv_start_streaming()`, `vidtv_start_feed()/stop_feed()`, `vidtv_bridge_dvb_init()`, fake I2C algorithm, `vidtv_bridge_probe()/remove()`.
- Integration/risk/study notes: integrates DVB adapter/demux/dmxdev/media-device plus `vidtv_mux`; only `fe[0]` is streamed; visible risks include `mux_buf_sz_pkts` help saying “multiples of 188 bytes” while `vidtv_start_streaming()` assigns it directly without multiplying, missing `i2c_del_adapter()` in normal remove, and probe error paths after partial init not obviously unwinding all registered DVB resources.
