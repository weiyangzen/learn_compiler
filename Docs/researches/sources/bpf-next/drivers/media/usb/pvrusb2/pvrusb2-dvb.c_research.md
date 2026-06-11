# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-dvb.c

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-dvb.c`
**Purpose:** DVB-side frontend/demux integration for pvrusb2, turning the shared pvr2 stream into a DVB transport stream source with kernel-threaded feed handling. **Key symbols/config:** `pvr2_dvb_feed_thread()`, `pvr2_dvb_stream_start/end()`, `pvr2_dvb_ctrl_feed()`, `pvr2_dvb_frontend_init()`, `pvr2_dvb_create()`. **Deps/integration:** depends on the pvr2 context/channel/stream abstractions plus Linux DVB core; uses board-provided `pvr2_dvb_props` callbacks from device descriptors. **Risks:** manual buffer allocation and feed thread lifecycle are nontrivial; cleanup has to unwind thread, streaming, frontend registration, and module-probed I2C clients in the right order. **Study notes:** the key bridge is `dvb_dmx_swfilter()` consuming bytes from ready `pvr2_buffer`s.
