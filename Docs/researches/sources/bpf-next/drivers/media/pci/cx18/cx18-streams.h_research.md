# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-streams.h

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-streams.h`
- Purpose: exports stream lifecycle and handle lookup APIs plus inline helpers for stream-enabled checks and deferred firmware queue loading.
- Important symbols: `CX18_ENC_STREAM_TYPE_IDX_FW_MDL_MIN`; `cx18_stream_enabled()` encodes whether a stream is operational based on video device, DVB enablement, or IDX buffer config; `cx18_stream_load_fw_queue()` schedules work; `cx18_stream_put_mdl_fw()` requeues a returned MDL and kicks the worker.
- Dependencies: uses `struct cx18_stream`, workqueues, and queue helpers.
- Integration role: lightweight control surface used across the cx18 driver to test stream availability and push MDLs back toward firmware asynchronously.
- Risks: `cx18_stream_enabled()` mixes three enablement models; callers must understand that IDX is special and not backed by a `video_dev`.
- Study notes: deferred queue loading via workqueue avoids directly feeding firmware from every call site.
