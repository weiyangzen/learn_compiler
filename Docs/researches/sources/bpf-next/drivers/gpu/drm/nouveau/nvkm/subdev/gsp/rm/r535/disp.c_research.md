# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/disp.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/disp.c`
- Purpose: large RM-backed display implementation covering channel allocation, output discovery, DP/HDMI/backlight control, hotplug/IRQ events, and NVKM display object creation.
- Important symbols: channel helpers (`r535_chan_user`, `r535_dmac_alloc/init`, `r535_curs_init`), output control (`r535_sor_*`, `r535_dp_*`, `r535_tmds_edid_get`), discovery/acquire logic (`r535_outp_new`, `r535_outp_acquire`, `r535_outp_inherit`), event handlers (`r535_disp_hpd`, `r535_disp_irq`), and lifecycle (`r535_disp_oneinit/init/fini/new`, exported `r535_disp` RM API).
- Dependencies/integration: depends on RM control/alloc transport, ACPI `_DSM` for brightness state, DP AUX and MST controls, direct MMIO for some HDMI/vblank paths, RAMHT, GSP interrupt routing, and GPU-class tables.
- Risks/study notes: this mixes RM RPC with direct register access and many protocol-specific control structs; several hooks are stubbed or TODO-like; resource lifetime across suspend/events/channels is complex and worth tracing carefully.
