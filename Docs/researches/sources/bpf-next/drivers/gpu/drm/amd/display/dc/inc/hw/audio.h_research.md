# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/audio.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/audio.h`
- Audio block abstraction for HDMI/DP audio endpoint control.
- `audio_funcs` handles endpoint validation, init, AZ enable/disable/configure, HBR disable, DTO setup, and destruction; `struct audio` stores instance id, enable state, context, and vtable.
- Integration/risk notes: used from `resource_pool.audios` and per-stream `stream_resource.audio`. Risks are signal/pll/CRTC synchronization bugs because configuration spans display timing and link properties.
