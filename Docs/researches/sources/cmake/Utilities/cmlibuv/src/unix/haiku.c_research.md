# Research: sources/cmake/Utilities/cmlibuv/src/unix/haiku.c

## Purpose
Supplies Haiku-specific implementations of libuv system information APIs such as executable path discovery, memory totals, uptime, RSS estimation, and CPU inventory.

## Important APIs/data structures
- Exported functions: `uv_loadavg`, `uv_exepath`, `uv_get_free_memory`, `uv_get_total_memory`, `uv_get_constrained_memory`, `uv_get_available_memory`, `uv_resident_set_memory`, `uv_uptime`, `uv_cpu_info`.
- Haiku OS structures: `system_info`, `thread_info`, `area_info`, `cpu_topology_node_info`.

## Control flow
- `uv_loadavg` returns zeroes because Haiku does not expose the same load average concept here.
- `uv_exepath` queries Haiku's image path via `find_path`, then copies it out with `uv__strscpy` and updates the caller-visible length.
- Memory helpers read `system_info`; constrained memory is reported as unknown and available memory simply mirrors free memory.
- `uv_resident_set_memory` walks all areas for the current team and sums `area.ram_size`.
- `uv_uptime` converts `system_time()` microseconds since boot into seconds.
- `uv_cpu_info` first reads topology to infer a default core frequency, then allocates one `uv_cpu_info_t` per CPU from `system_info.cpu_count`, filling model as `"unknown"` and speed from the discovered frequency.

## Dependencies
- Haiku kernel/user APIs from `<FindDirectory.h>` and `<OS.h>`.
- Internal allocation/string helpers from `internal.h`.

## Integration points
- Provides platform overrides consumed by the portable libuv API layer; callers elsewhere in libuv do not need Haiku-specific branches.
- Returned `uv_cpu_info_t` arrays follow the same ownership model as other platforms and must be freed by the standard libuv cleanup path outside this file.

## Risks
- Load average and CPU model data are placeholders, so feature parity with Linux/BSD is intentionally incomplete.
- `uv_cpu_info` allocates a model string for each CPU; any mismatch with the generic free path would leak.
- `uv_exepath` length handling depends on `uv__strscpy` semantics and deliberately adjusts `*size`, so off-by-one regressions are possible.

## Test/build signals
- Build signals: pure Haiku translation unit with no fallback logic.
- Tests should validate non-empty executable path, monotonic uptime, sane memory totals, RSS > 0 for a live process, and CPU count matching the OS report even if model strings remain `"unknown"`.
