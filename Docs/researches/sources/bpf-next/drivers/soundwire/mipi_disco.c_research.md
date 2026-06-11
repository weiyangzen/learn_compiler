# Research: sources/bpf-next/drivers/soundwire/mipi_disco.c

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/mipi_disco.c`
- Purpose: generic parser for MIPI DisCo firmware properties for masters and slaves.
- Important symbols/config:
  - `sdw_master_read_prop()` reads link child-node properties such as supported clock-stop modes, frequencies, gears/scales, default frame parameters, and error threshold.
  - `sdw_slave_read_prop()` reads peripheral capabilities, port lists, DP0 properties, DPn properties, and lane mappings.
  - Helpers: `sdw_slave_read_dp0()`, `sdw_slave_read_dpn()`, `sdw_slave_read_lane_mapping()`, boolean property adapters.
- Dependencies/integration:
  - Used directly by bus drivers or wrapped/extended by platform-specific `read_prop` callbacks such as Intel’s.
  - Relies on generic `device_property_*` / `fwnode_property_*` accessors.
- Risks:
  - Several allocation/error paths return without always dropping child-node refs immediately.
  - Property names are spec-driven and strict; malformed firmware yields partial capabilities.
  - `wake_capable` is derived by negating `"mipi-sdw-wake-up-unavailable"`, which is easy to misread.
- Study notes: this file defines the firmware contract most other code assumes. Understanding `bus->prop` and `slave->prop` starts here.
