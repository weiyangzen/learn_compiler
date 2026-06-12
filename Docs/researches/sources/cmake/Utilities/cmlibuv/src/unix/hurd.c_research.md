# Research: sources/cmake/Utilities/cmlibuv/src/unix/hurd.c

## Purpose
Implements GNU Hurd-specific system information hooks for libuv, covering executable path, RSS, memory totals, uptime, load average, and CPU inventory.

## Important APIs/data structures
- Exported functions: `uv_exepath`, `uv_resident_set_memory`, `uv_get_free_memory`, `uv_get_total_memory`, `uv_uptime`, `uv_loadavg`, `uv_cpu_info`, `uv_get_constrained_memory`, `uv_get_available_memory`.
- Uses Mach/Hurd structures such as `task_basic_info`, `vm_statistics`, `host_basic_info_data_t`.

## Control flow
- `uv_exepath` calls `proc_get_exe` through Hurd process APIs, copies the returned path into the caller buffer with `uv__strscpy`, and reports the copied length without surfacing truncation as an error.
- RSS and memory helpers query Mach task/host info; failures map to libuv errors or zero values depending on API contract.
- `uv_uptime` and `uv_loadavg` first try Linux-style `/proc` files and otherwise leave TODO-style fallback gaps (`uv_uptime` returns `UV__ERR(EIO)` on failure, `uv_loadavg` silently leaves defaults).
- `uv_cpu_info` only reports CPU count and allocates zero-filled per-CPU entries; detailed model/timing data is intentionally unimplemented.
- Constrained memory is reported unknown and available memory aliases free memory.

## Dependencies
- Hurd and Mach APIs from `<hurd.h>`, `<hurd/process.h>`, `<mach/task_info.h>`, `<mach/vm_statistics.h>`, `<mach/vm_param.h>`.
- Internal helpers such as `uv__slurp`, `uv__strscpy`, allocation wrappers, and error mapping macros.

## Integration points
- Supplies the Hurd implementation of generic libuv system metrics so higher-level code can stay platform-agnostic.
- Reuses common `/proc` parsing helpers from the Unix core where Hurd exposes compatible procfs content.

## Risks
- Several features are explicitly incomplete: load average fallback, CPU model/times, and constrained memory.
- `uv_exepath` relies on Hurd string buffer conventions that the file comments describe as provisional.
- Mixing Mach APIs with procfs fallbacks means behavior may differ significantly depending on what parts of Hurd are mounted/configured.

## Test/build signals
- Build signals: `_GNU_SOURCE` plus Hurd/Mach headers mark this as a niche platform port.
- Tests should cover path truncation behavior, procfs-present vs procfs-absent uptime/loadavg outcomes, basic memory reporting, and the fact that CPU info only guarantees count allocation rather than detailed metadata.
