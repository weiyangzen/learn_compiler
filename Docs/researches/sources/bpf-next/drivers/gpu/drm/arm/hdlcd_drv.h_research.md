# Research: sources/bpf-next/drivers/gpu/drm/arm/hdlcd_drv.h

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/hdlcd_drv.h`
Header for HDLCD runtime state and MMIO helpers. `struct hdlcd_drm_private` owns the embedded `drm_device`, MMIO base, clock, CRTC/plane, IRQ, and optional debug counters; `hdlcd_write()`/`hdlcd_read()` are the core register accessors used everywhere else. Study note: the header declares `hdlcd_set_scanout()` but this subset does not show a definition.
