# Research: sources/bpf-next/drivers/block/zram/zcomp.c

Source group: `group-001070-f6bc5fc3ca24`
Grouped report: `Docs/researches/groups/group-001070-f6bc5fc3ca24_research.md`

## `sources/bpf-next/drivers/block/zram/zcomp.c`
Purpose: shared zram compression frontend that registers available backends, manages per-CPU compression streams, and exposes a backend-agnostic API for compress/decompress operations. Important symbols: static `backends[]` registry compiled from Kconfig, `zcomp_strm_init()/free()`, `lookup_backend_ops()`, `zcomp_stream_get()/put()`, `zcomp_compress()/decompress()`, CPU hotplug hooks `zcomp_cpu_up_prepare()`/`zcomp_cpu_dead()`, and public constructors `zcomp_create()/destroy()`. Dependencies/integration: depends on every enabled backend header, sysfs string matching for backend names, per-CPU allocation, and CPU hotplug state `CPUHP_ZCOMP_PREPARE`.

Risks/study notes: concurrency is centered on one mutexed stream per CPU; `zcomp_stream_get()` explicitly handles migration races where a CPU’s stream may have been freed between `raw_cpu_ptr()` and locking. `zcomp_init()` calls backend `setup_params()` once per compressor instance, so `zcomp_params` is immutable shared state while request-time scratch state stays per CPU. The code assumes at least one backend is compiled and enforces that with `BUILD_BUG_ON(ARRAY_SIZE(backends) <= 1)`.
