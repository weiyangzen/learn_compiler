# Research: sources/cmake/Utilities/cmlibuv/src/unix/ibmi.c

## Purpose
Provides IBM i / PASE-specific implementations of libuv platform APIs, especially system metrics, interface enumeration, and process-title compatibility stubs, while bridging between ASCII and EBCDIC IBM i program interfaces.

## Important APIs/data structures
- Exported functions: `uv_get_free_memory`, `uv_get_total_memory`, `uv_get_constrained_memory`, `uv_get_available_memory`, `uv_loadavg`, `uv_resident_set_memory`, `uv_uptime`, `uv_cpu_info`, `uv_interface_addresses`, `uv_setup_args`, `uv_set_process_title`, `uv_get_process_title`, `uv__process_title_cleanup`, `uv__ahafs_event`.
- IBM i helper routines: `get_ibmi_system_status`, `get_ibmi_physical_address`, `init_process_title_mutex_once`, `iconv_e2a`, `iconv_a2e`.
- Key structures:
  - `SSTS0200`: receiver for `QWCRSSTS` system status.
  - `LIND0500`: receiver for line description/MAC address lookup.
  - `errcode_s`: IBM i API error structure.
- Global state: `original_exepath`, `process_title_mutex`, `process_title_mutex_once`.

## Control flow
- EBCDIC/ASCII translation helpers convert strings passed into and returned from native IBM i program objects.
- `get_ibmi_system_status` resolves and invokes `QWCRSSTS` through `_RSLOBJ2` and `_PGMCALL`; memory and load helpers read fields from that structure.
- Memory functions return `main_storage_size * 1024`, constrained memory is unknown, and available memory aliases free memory.
- `uv_loadavg` synthesizes all three load averages from IBM i processing-unit usage percent rather than a Unix scheduler metric.
- `uv_cpu_info` allocates one record per online processor but fills only count/model placeholders and zero times.
- `uv_interface_addresses` uses `Qp2getifaddrs` for IP data, then performs extra IBM i line-description lookups through `QDCRLIND` to fill MAC addresses, including VLAN-name heuristics.
- `uv_setup_args` resolves and stores the executable path under a one-time mutex, supporting later process-title APIs even though actual title mutation is stubbed.
- `uv_set_process_title` and `uv_get_process_title` are effectively no-ops, and `uv__ahafs_event` is a linker-satisfying stub.

## Dependencies
- IBM i / PASE APIs: `_PGMCALL`, `_RSLOBJ2`, `Qp2getifaddrs`, system program objects `QWCRSSTS` and `QDCRLIND`, assorted `<as400_*>` headers.
- Standard socket/interface headers for address copying.
- Internal libuv helpers for allocation, path search, mutex initialization, and error codes.

## Integration points
- Serves as the IBM i platform layer for generic libuv APIs queried by runtimes and tooling.
- `uv_setup_args` ties into generic process initialization expectations from elsewhere in libuv.
- The stubbed `uv__ahafs_event` matches declarations in `internal.h` so AIX/IBM-family build combinations link cleanly.

## Risks
- Native IBM i program calls require careful EBCDIC conversion and fixed-width buffer handling; any mismatch corrupts arguments silently.
- Several APIs are partial implementations: uptime is `UV_ENOSYS`, RSS is always zero, process-title APIs do not expose real state, CPU metrics are placeholders.
- Interface MAC lookup relies on name heuristics for VLAN suffix stripping and may fail silently to all-zero addresses.
- Global `original_exepath` state is mutex-protected for writes here, but future readers elsewhere must honor the same discipline.

## Test/build signals
- Build signals: heavy dependence on IBM i headers and program-call ABI means this file is platform-specialized and likely not exercised in mainstream CI.
- Tests should focus on successful interface enumeration, non-crashing system-status queries, predictable stub behavior for process title/uptime, and correct operation when IBM APIs are unavailable or return errors.
