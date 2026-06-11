# Research: sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_crtc.c

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_crtc.c`
- Purpose: single-CRTC hardware implementation for TI LCDC, including mode programming, palette bootstrap, runtime enable/disable, vblank handling, and recovery from sync-loss storms.
- Important symbols/config: `struct tilcdc_crtc` tracks runtime state, flip event, frame-done waitqueue, palette DMA buffer, last-vblank timestamp, pending fb, and recovery work; `tilcdc_crtc_set_mode()` programs DMA, timing, clock, palette, and scanout; `tilcdc_crtc_irq()` handles EOF/vblank, underflow, palette load completion, sync loss, and frame done.
- Dependencies/integration: relies on `tilcdc_regs.h` MMIO helpers, DMA GEM framebuffers, one primary plane, runtime PM, and optional cpufreq-driven reclocking from the parent driver.
- Risks/study notes: palette loading is mandatory even for true-color modes; page-flip timing uses a safety-threshold heuristic near vblank; revision 1 and 2 diverge substantially in IRQ model and reset handling; sync-loss recovery on rev2 escalates to queued full disable/enable after repeated faults.
