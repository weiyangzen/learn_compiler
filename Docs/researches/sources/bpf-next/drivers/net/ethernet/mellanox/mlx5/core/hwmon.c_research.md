# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/hwmon.c

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/hwmon.c`
- Purpose: registers mlx5 temperature sensors with the Linux hwmon subsystem using the MTMP/MTCAP firmware registers.
- Important symbols: `struct mlx5_hwmon` collects channel descriptors/config arrays and the registered hwmon device. `mlx5_hwmon_query_mtmp()` is the central register accessor. `mlx5_hwmon_read/write/read_string/is_visible` implement hwmon ops.
- Configuration: module sensors are mapped starting at sensor index 64. Firmware temperatures are in 0.125 C units and converted to millidegrees via `mtmp_temp_to_mdeg`.
- Dependencies: hwmon core, mlx5 register field macros, module-count query API, bitmap helpers, and public port/device headers.
- Integration role: on registration, the driver discovers ASIC sensor count and optional module thermal monitoring, fills per-channel labels from MTMP, enables max-temp tracking, and exposes temperature/current-max/critical-threshold/reset-history attributes.
- Risks: module monitoring capability is inferred by querying the mapped module sensor and checking whether `temperature` is nonzero; that is a heuristic tied to current firmware behavior. Initialization allocates several dynamically sized arrays and aborts on partial failures. Reads are per-access register transactions, so user polling can create FW traffic.
- Study notes: the file is mostly hwmon plumbing around MTMP. The interesting device-specific parts are sensor indexing, label extraction, and max-temp enable/reset semantics.
