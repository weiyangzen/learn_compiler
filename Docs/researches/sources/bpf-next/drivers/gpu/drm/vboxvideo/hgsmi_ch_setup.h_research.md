# Research: sources/bpf-next/drivers/gpu/drm/vboxvideo/hgsmi_ch_setup.h

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/hgsmi_ch_setup.h`
- Purpose: setup-channel constants and structures for host-flag location reporting and shared host flags layout.
- Important symbols: `HGSMI_CC_HOST_FLAGS_LOCATION`, `struct hgsmi_buffer_location`, host flag bits `HGSMIHOSTFLAGS_*`, `struct hgsmi_host_flags`.
- Dependencies/configuration: shared between low-level HGSMI setup and higher-level IRQ logic.
- Integration role: defines the ABI for the guest heap tail area where the host posts flags such as IRQ, VSYNC, hotplug, and cursor-capability events.
- Risks: packed structs and fixed bit meanings are protocol ABI; changes would need host compatibility.
- Study notes: `HOST_FLAGS_OFFSET` in `vbox_drv.h` points into the reserved guest-heap space for this structure.
