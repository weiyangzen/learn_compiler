# Research: sources/bpf-next/include/uapi/linux/dvb/dmx.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/dvb/dmx.h`
- DVB demux UAPI spanning section/PES filters and newer streaming buffers: core structs are `dmx_filter`, `dmx_sct_filter_params`, `dmx_pes_filter_params`, `dmx_stc`, `dmx_buffer`, `dmx_requestbuffers`, and `dmx_exportbuffer`, with ioctls from `DMX_SET_FILTER` to `DMX_REQBUFS/QUERYBUF/QBUF/DQBUF/EXPBUF`.
- Integration is between frontend streams, decoders, DVR, and memory-mapped demux buffers, with explicit DMABUF export support; study the input/output routing enums, buffer flag diagnostics, and the mix of legacy filter ioctls with queue-based streaming ABI.
