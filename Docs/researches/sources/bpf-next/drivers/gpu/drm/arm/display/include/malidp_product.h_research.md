# Research: sources/bpf-next/drivers/gpu/drm/arm/display/include/malidp_product.h

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/include/malidp_product.h`
- Purpose: product/core ID encoding helpers plus a compact config-ID union used in sysfs.
- Important symbols/configuration: `MALIDP_CORE_ID(...)` and extractors; product IDs `MALIDP_D71_PRODUCT_ID`, `MALIDP_D32_PRODUCT_ID`, `LINLONDP_D6_PRODUCT_ID`; `union komeda_config_id` bitfields for line size, pipelines, scalers, layers, rich layers.
- Dependencies/integration: consumed by device identification and sysfs reporting.
- Risks/study notes: bitfield layout in `union komeda_config_id` is ABI/compiler-layout-sensitive in theory, but here it is only used to synthesize a value locally for display.
