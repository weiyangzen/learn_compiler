# Research: sources/bpf-next/include/media/videobuf2-dvb.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/media/videobuf2-dvb.h`
- Purpose: DVB-specific wrapper structures and helpers for integrating vb2 queues with demux/frontend/network DVB plumbing.
- Important symbols: `struct vb2_dvb`, `struct vb2_dvb_frontend`, `struct vb2_dvb_frontends`, plus registration/allocation helpers such as `vb2_dvb_register_bus()` and `vb2_dvb_alloc_frontend()`.
- Dependencies: pulls in `dvbdev`, `dmxdev`, `dvb_demux`, `dvb_net`, `dvb_frontend`, and `videobuf2-v4l2.h`; comments note an architectural mismatch because `vb2_thread` still depends on V4L2-flavored vb2.
- Integration role: packages a `vb2_queue` together with demux and frontend state so DVB drivers can expose buffered capture paths using the same vb2 machinery as V4L2.
- Risks: ownership is split: some fields are “job of the driver”, others are managed by register/unregister helpers. Misunderstanding that boundary can lead to leaked frontend/demux state.
- Study notes: this header is mainly composition and lifecycle wiring, not buffer semantics; read it together with vb2 core if tracing DVB streaming paths.
