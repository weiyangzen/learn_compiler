# Research: sources/bpf-next/drivers/fpga/of-fpga-region.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/of-fpga-region.c`
- Purpose: Device-tree integration for FPGA regions, including overlay-triggered reconfiguration.
- Important symbols: `of_fpga_region_get_mgr()`, `of_fpga_region_get_bridges()`, overlay parser `of_fpga_region_parse_ov()`, overlay notifier `of_fpga_region_notify()`, platform driver probe/remove.
- Dependencies: OF core, overlay notifier API, FPGA region/manager/bridge frameworks, platform bus.
- Integration role: Turns DT `fpga-region` nodes and overlays into runtime FPGA programming requests with optional bridge lists and manager inheritance from parent regions.
- Risks: Overlay validation is strict: child regions in an overlay may not specify `firmware-name`. Bridge lookup can fail with `-EBUSY` if a parent bridge is already in use.
- Study notes: The main flow is “parse overlay properties -> allocate `fpga_image_info` -> call `fpga_region_program_fpga()` before overlay applies”. It couples DT reconfiguration with the generic region sequencing.
