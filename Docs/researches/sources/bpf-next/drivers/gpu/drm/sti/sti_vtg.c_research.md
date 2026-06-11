# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_vtg.c

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_vtg.c`
- Purpose: STMicroelectronics VTG (video timing generator) platform driver that programs timing registers, exposes helper math for pixel/line numbering, and emits top/bottom field events through a raw notifier chain.
- Important symbols: `struct sti_vtg`, `struct sti_vtg_sync_params`, `vtg_regs_offs[]`, delay constants (`HDMI_DELAY`, `DVO_DELAY`, `AWG_DELAY_*`), register programming helpers `vtg_set_output_window()`, `vtg_set_hsync_vsync_pos()`, `vtg_set_mode()`, IRQ handlers `vtg_irq()` / `vtg_irq_thread()`.
- Dependencies: Linux platform/of/IRQ/notifier APIs, DRM mode structs/flags, memory-mapped IO via `readl/writel`, local interface from `sti_vtg.h` and `sti_drv.h`.
- Integration role: clients locate the block with `of_vtg_find()`, call `sti_vtg_set_config()` with a `drm_display_mode`, and register for field notifications with `sti_vtg_register_client()`; probe binds the MMIO region and threaded IRQ.
- Risks: most programming paths explicitly assume progressive scan (“Only progressive supported for now”), yet `sti_vtg_get_line_number()` still has interlace handling; negative delay handling mixes signed temporaries with unsigned register packing and needs careful review if new outputs or interlaced modes are added.
- Study notes: VTG sync outputs are hard-wired to four IDs (`HDMI`, `HDDCS`, `HDF`, `DVO`) with per-output phase offsets; threaded IRQ converts raw status into `VTG_TOP_FIELD_EVENT` vs `VTG_BOTTOM_FIELD_EVENT` and passes the stored `drm_crtc *` as notifier data.
