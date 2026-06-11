# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_dev.c

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_dev.c`
- Purpose: core device lifecycle for Komeda hardware discovery, DT parsing, sysfs/debugfs exposure, suspend/resume, and top-level `komeda_dev` creation/destruction.
- Important symbols/configuration: debugfs register dump, sysfs attrs `core_id`, `config_id`, `aclk_hz`; `komeda_parse_dt`; `komeda_dev_create/destroy`; `komeda_dev_resume/suspend`.
- Dependencies/integration: relies on chip-specific `komeda_identify_func` from OF match data, then calls chip `init_format_table`, `enum_resources`, and core `komeda_assemble_pipelines`.
- Risks/study notes: teardown ordering matters because this code mixes devm-managed resources with manual cleanup. One suspicious point is `komeda_dev_destroy` calling `clk_prepare_enable(mdev->aclk)` before tearing down, which is unusual and worth double-checking in runtime-power debugging.
