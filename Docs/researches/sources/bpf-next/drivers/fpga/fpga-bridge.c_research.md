# Research: sources/bpf-next/drivers/fpga/fpga-bridge.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/fpga-bridge.c`
- Purpose: Core FPGA bridge framework. It registers bridge devices, provides exclusive get/put APIs, sysfs state/name exposure, and helper operations on lists of bridges.
- Important symbols: `fpga_bridge_enable()/disable()`, `of_fpga_bridge_get()`, `fpga_bridge_get()`, bridge list helpers `fpga_bridges_enable/disable/put()`, registration API `__fpga_bridge_register()`.
- Dependencies: Class/device core, OF lookup helpers, module refcounting, and bridge ops from `linux/fpga/fpga-bridge.h`.
- Integration role: Used by FPGA regions to freeze/unfreeze paths around reconfiguration; region code operates on lists of these bridge objects instead of device-specific code.
- Risks: Exclusivity is `mutex_trylock()` based, so callers get `-EBUSY` rather than blocking. `fpga_bridges_enable/disable()` do not roll back partial progress on failure.
- Study notes: The framework is intentionally thin. Actual bridge semantics live in low-level `br_ops`; this file mostly standardizes lifetime, lookup, and sequencing.
