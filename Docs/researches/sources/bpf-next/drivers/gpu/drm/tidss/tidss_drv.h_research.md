# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_drv.h

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_drv.h`
- Purpose: shared TIDSS driver-private definitions.
- Important symbols/config: `struct tidss_device` stores the DRM device, SoC feature pointer, DISPC handle, external-VP-clock flags, CRTC/plane/OLDI arrays, IRQ number, and `irq_mask` protected by `irq_lock`; `TIDSS_MAX_PORTS/PLANES/OLDI_TXES` fix array sizing.
- Dependencies/integration: included by nearly every TIDSS source file; `to_tidss()` and `dispc_irq_t` unify private casting and interrupt-mask typing.
- Risks/study notes: the static maxima shape array indexing across the driver, so feature tables must never exceed them; `is_ext_vp_clk[]` is a key coordination point with OLDI and VP clock validation.
