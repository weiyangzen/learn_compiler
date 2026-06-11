# Research: sources/bpf-next/include/media/dvb_vb2.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/dvb_vb2.h`
Purpose: DVB-specific wrapper around videobuf2 for mmap/streaming demux/DVR buffers. Important symbols: `enum dvb_vb2_states`, `struct dvb_buffer`, `struct dvb_vb2_ctx`, config-dependent stubs, and wrappers for init/release/stream/qbuf/dqbuf/mmap/fill/poll. Dependencies: videobuf2 core plus DVB demux buffer ABI from `<linux/dvb/dmx.h>`. Risks/study notes: behavior changes sharply with `CONFIG_DVB_MMAP`; buffer filling is incremental (`offset`/`remain`) and stateful, so producers must honor flush/flags/count semantics to avoid userspace-visible corruption.
