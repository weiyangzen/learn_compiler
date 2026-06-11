# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/device.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/device.c`
- Purpose: RM device/subdevice creation plus asynchronous event object management.
- Important symbols: `r535_gsp_device_ctor()`, `r535_gsp_subdevice_ctor()`, `r535_gsp_device_event_ctor()/get()`, `r535_gsp_event_dtor()`, and exported `r535_device`.
- Dependencies/integration: relies on RM alloc/control paths and event-notification control commands; used by display and other RM-managed subsystems that need internal/device-scoped objects.
- Risks/study notes: event lifetime is list-managed under the GSP client mutex; handle values like `0x007e0000` are externally significant.
