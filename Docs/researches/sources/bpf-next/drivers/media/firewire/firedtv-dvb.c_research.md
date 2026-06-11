# Research: sources/bpf-next/drivers/media/firewire/firedtv-dvb.c

Source group: `group-002128-f13df4ed3661`
Grouped report: `Docs/researches/groups/group-002128-f13df4ed3661_research.md`

## `sources/bpf-next/drivers/media/firewire/firedtv-dvb.c`
- Purpose: DVB adapter/demux/net/frontend registration and PID feed management for FireDTV.
- Important symbols: `alloc_channel()/dealloc_channel()/collect_channels()` manage up to 16 hardware PID slots; `fdtv_start_feed()` and `fdtv_stop_feed()` map demux feeds onto hardware filters or full-TS mode; `fdtv_dvb_register()` builds the DVB adapter stack.
- Dependencies: DVB adapter, demux, dmxdev, dvb_net, frontend registration APIs, plus AV/C tuning/PID commands.
- Integration role: bridges Linux DVB demux abstractions onto the FireDTV hardware PID filter model.
- Risks: fixed 16-channel hardware limit; PID `8192` is treated specially as “get full TS”; demux stop logic follows standard DVB demux conventions but is intricate and easy to regress; synchronization is only around channel state, not broader device state.
- Study notes: channel slot index is stored in `dvbdmxfeed->priv`, so slot lifetime is tied to feed lifecycle.
