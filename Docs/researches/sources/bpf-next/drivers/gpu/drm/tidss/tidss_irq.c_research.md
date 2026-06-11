# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_irq.c

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_irq.c`
- Purpose: TIDSS IRQ masking, vblank enable/disable, top-half dispatch, and resume-time reprogramming.
- Important symbols/config: `tidss_irq_update()` writes `tidss->irq_mask` into hardware; handler decodes aggregated DISPC IRQ bits and fans them out to CRTC vblank/frame-done/error callbacks and plane underflow reporting.
- Dependencies/integration: relies on `dispc_read_and_clear_irqstatus()` and `dispc_set_irqenable()` for hardware interaction; uses plane/crtc arrays populated by KMS init.
- Risks/study notes: `tidss_irq_install()` computes an initial software mask but does not itself program hardware, so effective enablement depends on later resume/update paths; all register accesses are serialized under `irq_lock`.
