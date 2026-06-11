# Research: sources/bpf-next/drivers/slimbus/stream.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/slimbus/stream.c`
- Purpose: generic SLIMbus stream lifecycle support: allocate, prepare ports/channels, enable/disable, unprepare, and free.
- Important symbols: `slim_stream_allocate()`, `slim_stream_prepare()`, `slim_stream_enable()`, `slim_stream_disable()`, `slim_stream_unprepare()`, `slim_stream_free()`; lookup tables `segdist_codes[]` and `slim_presence_rate_table[]` map audio rates to SLIMbus encoding.
- Dependencies/config: uses the private header types plus ALSA direction constants from `<uapi/sound/asound.h>`; delegates actual bus I/O to `slim_do_transfer()` or controller-specific `enable_stream`/`disable_stream`.
- Integration role: framework-side channel/port state machine for client drivers, with controller overrides for hardware-specific fast paths like Qualcomm NGD.
- Risks: `slim_stream_prepare()` ignores return values from `slim_connect_port_channel()` and does not unwind already allocated state on later failures; `slim_stream_enable()` also ignores failures from per-port define/activate helpers in the generic path.
- Study notes: the generic path emits standard core messages, while Qualcomm overrides collapse the whole activation sequence into vendor-specific user messages.
