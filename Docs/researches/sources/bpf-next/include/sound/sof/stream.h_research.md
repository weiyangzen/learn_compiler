# Research: sources/bpf-next/include/sound/sof/stream.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/stream.h`
Purpose: SOF stream/PCM parameter and position-report ABI. Important items are rate-mask macros, frame/buffer/direction enums, `sof_ipc_host_buffer`, `sof_ipc_stream_params`, `sof_ipc_pcm_params(_reply)`, `sof_ipc_stream`, and timestamp/position structures; depends on `header.h`. Risks/study notes: this is another core binary boundary with packed structs, flex `ext_data`, and many timestamp-validity flags that host code must interpret carefully.
