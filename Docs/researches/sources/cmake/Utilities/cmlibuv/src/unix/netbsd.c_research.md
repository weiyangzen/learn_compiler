# Research: sources/cmake/Utilities/cmlibuv/src/unix/netbsd.c

## Purpose
Implements NetBSD-specific loop backend selection and platform system information helpers, plus a sysctl-backed random source.

## Important APIs/data structures
- Backend functions: `uv__platform_loop_init`, `uv__platform_loop_delete`.
- Metrics/system APIs: `uv_loadavg`, `uv_exepath`, `uv_get_free_memory`, `uv_get_total_memory`, `uv_get_constrained_memory`, `uv_get_available_memory`, `uv_resident_set_memory`, `uv_uptime`, `uv_cpu_info`, `uv__random_sysctl`.
- Uses NetBSD structures such as `loadavg`, `uvmexp`, `kinfo_proc2`.

## Control flow
- `uv__platform_loop_init` delegates to `uv__kqueue_init`, making `kqueue.c` the actual polling backend.
- `uv_loadavg`, memory totals, and uptime are pulled from `sysctl`.
- `uv_exepath` reads `KERN_PROC_PATHNAME` into an intermediate buffer because partial-path retrieval is unreliable for long names, then copies into the caller buffer.
- `uv_resident_set_memory` opens a `kvm` descriptor, queries the current process, converts pages to bytes, and returns `UV_EPERM` on failure.
- `uv_cpu_info` gathers CPU model, count, speed, and cumulative times via `sysctlbyname`, allocates the result array, and duplicates the shared model string per CPU.
- `uv__random_sysctl` repeatedly reads `KERN_ARND` in chunks to fill an arbitrary buffer.

## Dependencies
- NetBSD/BSD facilities: `kqueue`, `sysctl`, `kvm`, `uvm`, `KERN_ARND`.
- Shared libuv helpers for allocation, string copy, and error mapping.

## Integration points
- Supplies the NetBSD implementation for generic loop init and system-info APIs.
- Uses the common BSD `kqueue` backend defined in `kqueue.c`.
- `uv__random_sysctl` feeds the generic random subsystem on platforms where that path is selected.

## Risks
- `uv_resident_set_memory` depends on `kvm`, which can fail due to permissions or system configuration.
- `uv_cpu_info` duplicates model strings per CPU, so cleanup symmetry elsewhere is required.
- `uv_exepath` notes a known vnode translator limitation; behavior around very long executable names is platform-sensitive.
- Constrained memory is unimplemented and available memory simply mirrors free memory.

## Test/build signals
- Build signals: this file is the NetBSD platform adapter layered over shared BSD backend code.
- Tests should cover successful loop creation, executable path retrieval, `KERN_ARND` random fills, CPU enumeration, and graceful handling of `kvm` failures.
