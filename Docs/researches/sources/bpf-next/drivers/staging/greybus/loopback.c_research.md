# Research: sources/bpf-next/drivers/staging/greybus/loopback.c

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/loopback.c`
- Purpose: loopback test/benchmark driver for Greybus loopback modules. It exposes sysfs/debugfs controls, runs synchronous or asynchronous ping/transfer/sink tests, and collects latency/throughput stats.
- Important symbols: `struct gb_loopback` holds connection, worker thread, kfifo for raw latencies, stats, and tunables; `gb_loopback_fn()` is the load-generation thread; `gb_loopback_operation_sync()` and `gb_loopback_async_operation()` abstract request submission; `gb_loopback_request_handler()` implements module-side echo behavior.
- Configuration: sysfs attributes control `type`, `size`, `us_wait`, `iteration_max`, `async`, `timeout`, and `outstanding_operations_max`; debugfs exposes per-request raw latencies; `kfifo_depth` is a module parameter.
- Dependencies/integration: Greybus core including latency-tag support, device/class registration, debugfs, kthreads, waitqueues, kfifo, runtime PM.
- Risks: many moving pieces interact: async completion accounting, timeout handling, PM lifetime, and stats windows; comment/API mismatches exist in macro remnants (`gb_loopback_check_attr(gb, bundle)` vs actual signature); throughput/request-rate metrics are windowed and reset-dependent, so interpretation requires care.
- Study notes: this file is both a functional driver and a benchmarking harness. Focus on `gb_loopback_check_attr()` and `gb_loopback_fn()` to understand how user-written sysfs values trigger test execution.
