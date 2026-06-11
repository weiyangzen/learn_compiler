# Research: sources/bpf-next/drivers/soc/mediatek/mtk-socinfo.c

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mtk-socinfo.c`
Purpose: identifies MediaTek SoCs from NVMEM cells and registers a `soc_device` entry exposing manufacturer/family/soc_id.

Important symbols/config:
- `socinfo_data_table[]` maps one or two NVMEM cell values to `soc_name`, `segment_name`, and `marketing_name`.
- `mtk_socinfo_read_cell()` locates child NVMEM cells `socinfo-data1` and `socinfo-data2` under the parent node and reads raw `u32` values by offset.
- `mtk_socinfo_get_socinfo_data()` matches runtime cell data against the table; `mtk_socinfo_create_socinfo_node()` registers the resulting identity with `SOC_BUS`.

Dependencies/integration:
- Uses NVMEM consumer APIs, `soc_device_register()`, and platform-driver plumbing.
- Enabled by default from Kconfig when the MediaTek eFuse NVMEM provider is present.

Risks/study notes:
- `segment_name` is stored but not used in `soc_device_attribute`; only family and soc_id are surfaced here.
- Matching is a linear table scan with partial comparison up to the number of available cells; duplicate first-cell values rely on the second cell to disambiguate.
- Unknown IDs only log and fail probe; there is no fallback generic MediaTek identity.
