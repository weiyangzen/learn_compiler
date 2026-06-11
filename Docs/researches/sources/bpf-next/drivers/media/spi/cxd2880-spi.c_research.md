# Research: sources/bpf-next/drivers/media/spi/cxd2880-spi.c

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/spi/cxd2880-spi.c`
- Purpose: SPI transport adapter that turns a Sony CXD2880 tuner/demod into a DVB adapter with demux support and hardware PID filtering.
- Important symbols: filter limits `CXD2880_MAX_FILTER_SIZE`, SPI transfer limits `BURST_WRITE_MAX` and `MAX_TRANS_PKT`, transport-buffer status struct `cxd2880_ts_buf_info`, PID filter config structs, and main state `struct cxd2880_dvb_spi`.
- SPI protocol: `cxd2880_write_reg()` writes register sub-addressed bursts; `cxd2880_spi_read_ts_buffer_info()` reads status via command `0x20`; `cxd2880_spi_read_ts()` pulls `packet_num * 188` bytes after a `0x10` command; `cxd2880_spi_clear_ts_buffer()` sends `0x03`.
- Demux/feed integration: `cxd2880_start_feed()` and `cxd2880_stop_feed()` maintain a 32-entry PID filter plus a special all-PID case for `pid == 0x2000`; changes are pushed to hardware through `cxd2880_update_pid_filter()`. When the first feed starts, a kernel thread begins polling TS buffer status and feeding packets into `dvb_dmx_swfilter()`.
- Probe path: optional `vcc` regulator enable, `dvb_register_adapter()`, frontend attach via `cxd2880_attach`, frontend registration, `dvb_dmx_init()`, `dvb_dmxdev_init()`, and demux frontend connect.
- Dependencies: SPI core, regulators, DVB adapter/frontend/demux infrastructure, and external CXD2880 frontend code via `"cxd2880.h"`.
- Risks: TS polling thread uses a fixed 500 ms batching policy and sleeps 10 ms when idle, so latency is intentionally buffered; PID table management is manual and slot-based; stop-feed error paths can overwrite `ret` with `kthread_stop()` failures. Probe also has a visible bug: `if (!tt || !rc || buffer)`-style issue does not exist here, but several paths assume hardware commands succeed before continuing.
- Study notes: the most important architecture point is that this file is transport/demux glue, not tuner/demod logic. Focus on the SPI command format, PID filter programming, and the TS polling thread.
