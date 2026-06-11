# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_drv.c

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_drv.c`
- Purpose: top-level platform DRM driver for TIDSS. It wires probe/remove/shutdown, runtime PM, device registration, DISPC init, OLDI init, KMS setup, IRQ install, and fbdev/client setup.
- Important symbols/config: `tidss_driver` declares GEM DMA + modeset + atomic support; `tidss_of_table` maps DT compatibles directly to `dispc_*_feats`; runtime helpers `tidss_runtime_get/put()` are the PM entry points used by commit code.
- Dependencies/integration: orchestrates `dispc_init()`, `tidss_oldi_init()`, `tidss_modeset_init()`, and `tidss_irq_install()` in probe order; PM resume/suspend delegate into `dispc_runtime_*()`.
- Risks/study notes: `pm_runtime_enable()` happens after `tidss_oldi_init()`, so pre-PM init paths must stay safe; non-PM builds manually call DISPC resume/suspend; error unwind is mostly explicit, so probe-order changes need careful rollback updates.
