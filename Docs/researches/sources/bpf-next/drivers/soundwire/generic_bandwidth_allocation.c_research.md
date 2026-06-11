# Research: sources/bpf-next/drivers/soundwire/generic_bandwidth_allocation.c

Source group: `group-003297-9cae8f258f4b`
Grouped report: `Docs/researches/groups/group-003297-9cae8f258f4b_research.md`

## `sources/bpf-next/drivers/soundwire/generic_bandwidth_allocation.c`
Purpose: generic bandwidth-allocation and port-parameter computation for SoundWire masters using grouped rates/lanes and optional clock scaling. Important symbols: `sdw_compute_params()`, `sdw_compute_slave_ports()`, `sdw_compute_bus_params()`, `sdw_compute_port_params()`, `sdw_compute_group_params()`, `sdw_get_group_count()`, `sdw_select_row_col()`, and lane-selection helpers. Dependencies: core runtime lists from `bus.h`, master/slave properties, stream states, and `is_clock_scaling_supported_by_slave()` from core bus logic.

Integration role: reusable policy layer selected by AMD/Intel Kconfig; given active stream topology, it chooses data rate/frame shape, may move traffic to nonzero lanes, and fills transport/port params for both master and slaves. Risks: lane allocation mutates `bus->lane_used_bandwidth` and per-port lane fields while reasoning about the current stream set, so sequencing across stream prepare/disable matters; allocation assumes grouped-rate arithmetic and current stream states are correct. Study notes: BPT (`SDW_STREAM_BPT`) is special-cased onto DP0; clock scaling is disabled globally if any attached slave reports no support.
