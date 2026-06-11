# Research: sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_kms.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_kms.h`
- Purpose: publishes RZ/G2L format metadata and KMS entry points.
- Important symbols: `struct rzg2l_du_format_info` with `fourcc`, V4L2 format, plane count, and horizontal subsampling; `rzg2l_du_format_info()`, `rzg2l_du_modeset_init()`, `rzg2l_du_dumb_create()`.
- Dependencies/configuration: forward-declares GEM and DMA-buf types for framebuffer/import-related helpers.
- Integration role: glue header between KMS, VSP, and driver code.
- Risks: declares `rzg2l_du_gem_prime_import_sg_table()` but no implementation is visible in this subset.
- Study notes: the format struct is intentionally small because RZ/G2L relies on VSP for most pixel handling.
