# Research: sources/bpf-next/drivers/base/test/test_async_driver_probe.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/base/test/test_async_driver_probe.c`
- Purpose: runtime test module for asynchronous vs synchronous driver probing behavior.
- Important symbols/config: `async_driver` with `PROBE_PREFER_ASYNCHRONOUS`, `sync_driver` with `PROBE_FORCE_SYNCHRONOUS`, `TEST_PROBE_DELAY`, `TEST_PROBE_THRESHOLD`, atomic counters for warnings/errors/timeouts/completions.
- Dependencies: platform bus, NUMA/topology helpers, `ktime`, module init/exit.
- Integration role: measures whether driver registration/device registration latency reflects expected async or sync probing semantics and records NUMA mismatches for async execution.
- Risks/study notes: this is timing-sensitive and sleeps for 5 seconds per probe, so it is environment-dependent rather than a deterministic unit test; failure cleanup and success criteria rely on all async probes finishing while sync cases are exercised.
