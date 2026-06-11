# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_cec.c

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_cec.c`
Despite the filename, this is a narrow HDMI hotplug/CEC-side interrupt helper: it maps registers, enables a clock, services threaded HPD/PORD interrupts, and exposes callback registration via `mtk_cec_set_hpd_event()` plus status query via `mtk_cec_hpd_high()`. Integration is with HDMI code through exported namespace symbols; study the IRQ clear sequence and note that this code does not implement full CEC messaging, keeps the clock enabled for the device lifetime, and treats HPD as `(PORD && HTPLG)`.
