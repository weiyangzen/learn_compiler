# Research: sources/bpf-next/fs/orangefs/orangefs-sysfs.c

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/orangefs-sysfs.c`
- Purpose: sysfs control/telemetry surface under `/sys/fs/orangefs`, including tunables, perf counters, cache settings, and simple read/write stats.
- Important symbols: `orangefs_sysfs_init()`, `orangefs_sysfs_exit()`, `orangefs_attr_show()/store()`, `sysfs_int_show()/store()`, `sysfs_service_op_show()/store()`, many `orangefs_attribute` instances and `kobj_type`s.
- Dependencies: kobject/sysfs framework, OrangeFS `PARAM` and `PERF_COUNT` service operations, feature flag `ORANGEFS_FEATURE_READAHEAD`, daemon liveness checks.
- Integration role: administrative interface for runtime knobs like op timeout, dcache/getattr/page-cache timeouts, readahead settings, and userspace-managed cache/perf parameters.
- Risks: many request paths return `-EINVAL` on both validation and transport failures, which hides detail; object creation is manual and repetitive; unsupported readahead settings are rejected when the feature bit is absent.
- Study notes: top-level integer stats (`reads`, `writes`) are kernel-local, while most deeper cache/perf attributes are pass-through RPCs to the userspace daemon.
