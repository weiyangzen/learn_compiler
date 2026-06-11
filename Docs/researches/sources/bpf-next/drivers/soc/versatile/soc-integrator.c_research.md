# Research: sources/bpf-next/drivers/soc/versatile/soc-integrator.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/versatile/soc-integrator.c`
- Purpose: reads Integrator core-module ID from syscon, registers a `soc_device`, and exposes custom sysfs attributes.
- Important symbols: `integrator_arch_str()`, `integrator_fpga_str()`, `integrator_soc_init()`, `integrator_groups`, static `integrator_coreid`.
- Dependencies/integration: uses DT match `arm,core-module-integrator`, syscon/regmap, `soc_device_register()`, and `device_initcall()`.
- Risks: global static `integrator_coreid` assumes one system instance; failure paths are coarse and mostly return `-ENODEV`.
- Study notes: the decoded fields are manufacturer, bus architecture, FPGA type, build, and revision letter.
