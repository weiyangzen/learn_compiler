# Research: sources/bpf-next/drivers/soc/versatile/soc-realview.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/versatile/soc-realview.c`
- Purpose: RealView SoC identification driver registering a `soc_device` and exposing a few sysfs attributes backed by a syscon core ID.
- Important symbols: `realview_arch_str()`, `realview_soc_probe()`, `realview_groups`, static `realview_coreid`.
- Dependencies/integration: platform driver matched on several RealView-compatible strings; uses `regmap` phandle lookup and `devm_add_action_or_reset()` to unregister the `soc_device`.
- Risks: `realview_coreid` is global/shared; the `fpga` attribute actually reports bus architecture text, so naming is historical rather than precise.
- Study notes: unlike the Integrator version, this is a normal platform driver rather than an initcall-only helper.
