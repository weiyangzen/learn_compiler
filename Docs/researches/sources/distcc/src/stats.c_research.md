# Research: sources/distcc/src/stats.c

## Purpose
Collects distccd runtime statistics from worker processes and serves them over a small HTTP endpoint.

## Important APIs/data structures
- Global `dcc_statspipe[2]` is the IPC channel from workers to the stats server.
- `struct stats_s` holds counters, moving averages, longest-job metadata, disk I/O rate, compile timeseries, and a linked list of recent `statsdata`.
- `dcc_stats_init()`, `dcc_stats_init_kid()`, `dcc_stats_event()`, and `dcc_stats_compile_ok()` are the write-side APIs.
- `dcc_stats_server()` runs the read/aggregate/HTTP loop.

## Control flow
Workers call `dcc_stats_event()` or `dcc_stats_compile_ok()`, which serialize a `statsdata` record into the pipe. The stats server listens on both the pipe and an HTTP socket with `select()`. Pipe records are consumed by `dcc_stats_process()`, which updates counters and compile activity windows; `dcc_stats_update_compile_times()` and `dcc_stats_calc_kid_avg()` maintain rolling statistics. On HTTP requests, `dcc_service_stats_request()` accepts the client, rechecks ACLs, formats a plaintext response, drains the request body, and writes the metrics snapshot back.

## Dependencies
Depends on daemon options, server networking, load/memory/disk helpers from `util.c`, and prefork child management via `dcc_manage_kids()`.

## Integration points
This module bridges per-job reporting in `serve.c` with operational monitoring. The HTTP response includes compile counters, longest job, load averages, process-state metrics, free tmp space, and available memory.

## Risks
The in-memory linked list of recent compile stats is manually managed and only prunes records older than two minutes. Pipe reads assume full struct reads. The HTTP server is intentionally minimal and ignores request contents beyond draining them. Metrics like `/proc` parsing and diskstats parsing are Linux-centric and degrade on other systems.

## Test/build signals
A working stats endpoint on `arg_stats_port`, increasing counters during compiles, and sensible rolling averages are the main signals. ACL enforcement on the stats port and clean child-to-server pipe setup are also important integration checks.
