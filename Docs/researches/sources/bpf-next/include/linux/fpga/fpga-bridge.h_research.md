# Research: sources/bpf-next/include/linux/fpga/fpga-bridge.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/fpga/fpga-bridge.h`
- Purpose: public API for FPGA bridge devices that gate traffic during reconfiguration.
- Important symbols:
  - `struct fpga_bridge_ops` with enable/query/remove hooks and sysfs attribute groups.
  - `struct fpga_bridge_info` and runtime `struct fpga_bridge`.
  - Lookup/reference APIs: `of_fpga_bridge_get`, `fpga_bridge_get/put`, enable/disable, list helpers.
  - Registration helpers/macros using `THIS_MODULE`.
- Dependencies: device model and `fpga-mgr.h` for `struct fpga_image_info`.
- Integration role: bridge objects sit between regions and managers to quiesce interconnect paths during programming.
- Risks: exclusivity is mutex-based; users must balance `get/put` and list-based acquisition. Bridge remove hook can affect device state during teardown.
- Study notes: the framework is intentionally parallel to manager/region headers, with `*_info` registration patterns repeated across all three.
