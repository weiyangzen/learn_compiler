# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_irq.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_irq.c`
Purpose: IRQ handlers for LS7A1000- and LS7A2000-style display controllers. Important symbols are `ls7a2000_dc_irq_handler()` and `ls7a1000_dc_irq_handler()`, which differ mainly in how interrupt status is acknowledged (write-1-to-clear vs write-0-clearing specific bits) before forwarding vblank events to DRM. Study note: the file documents a hardware-generation semantic split that other register code must respect.
