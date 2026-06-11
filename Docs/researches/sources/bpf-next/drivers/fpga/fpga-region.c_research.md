# Research: sources/bpf-next/drivers/fpga/fpga-region.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/fpga-region.c`
- Purpose: Core FPGA region framework. A region binds a manager plus zero or more bridges and provides the sequencing for safe reprogramming.
- Important symbols: `fpga_region_program_fpga()`, region registration APIs `__fpga_region_register*()`, class lookup `fpga_region_class_find()`, compat-id sysfs attribute.
- Dependencies: FPGA bridge and manager frameworks, device/class core, module refcounting.
- Integration role: High-level orchestration layer. It obtains exclusive region and manager ownership, gathers bridges, disables them, loads the bitstream through the manager, then re-enables bridges.
- Risks: Bridge disable/enable is not transactional; failures can leave bridge state changed. Successful programming intentionally leaves bridge references held if `get_bridges` supplied them, pushing cleanup responsibility to caller/lifecycle hooks.
- Study notes: This file is small but critical: it defines the standard “disable bridges -> program -> enable bridges” contract used by DT overlay reconfiguration.
