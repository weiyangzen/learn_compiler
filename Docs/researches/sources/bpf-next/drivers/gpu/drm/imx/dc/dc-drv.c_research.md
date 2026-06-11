# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-drv.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-drv.c`
- Purpose: top-level DRM driver/master component for the i.MX8 DC stack.
- Important symbols: `dc_drm_driver`, `dc_add_components()`, `dc_drm_bind()`, `dc_drm_unbind()`, PM callbacks, driver-registration table `dc_drivers[]`.
- Dependencies: DRM core/helpers, DMA GEM helpers, component framework, DT child enumeration, KMS init/uninit helpers.
- Integration role: discovers all child components, binds them into a `dc_drm_device`, initializes KMS, registers the DRM device, and manages runtime/system PM for the cfg clock.
- Risks: component matching walks both child and grandchild DT nodes; master bind failure after some setup relies on devm cleanup and `dc_kms_uninit()`; shutdown path assumes `priv->drm` is valid.
- Study notes: all subdrivers are registered together via `platform_register_drivers()` in module init.
