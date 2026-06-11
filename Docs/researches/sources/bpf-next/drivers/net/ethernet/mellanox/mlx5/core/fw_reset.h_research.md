# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fw_reset.h

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fw_reset.h`
- Purpose: declarations for the firmware reset subsystem.
- Important symbols: query/set/wait/verify lifecycle APIs plus event start/stop, drain, init, and cleanup entry points.
- Dependencies: `mlx5_core.h` and `netlink_ext_ack` via included headers.
- Integration role: lets core init/teardown and devlink-facing code use the reset machinery without exposing internal flags/work structs.
- Risks: call ordering matters but is not encoded in the interface; e.g. event start/stop and drain assume successful init.
- Study notes: use this as the map of externally consumed reset operations; implementation details live entirely in `fw_reset.c`.
