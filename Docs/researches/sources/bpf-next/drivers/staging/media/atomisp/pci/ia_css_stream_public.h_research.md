# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_stream_public.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_stream_public.h`
Public stream API and configuration model. `ia_css_stream_config` is broad: input mode/source, channel id, per-isys stream descriptors, input format/order, raw-buffering, continuous capture, MIPI buffer config, metadata config, and HALv3 raw-locking knobs; APIs cover stream create/start/stop/destroy, info, continuous capture controls, test-frame injection, per-stream/per-pipe ISP config updates, continuous raw-frame allocation/update, raw-frame unlock, and capture-pipe digital zoom toggle. Integration-wise this is the top-level orchestration surface above pipes. Risks: many mode/generation-specific semantics, deprecated fields, and asynchronous ownership around continuous buffers and locked raw frames.
