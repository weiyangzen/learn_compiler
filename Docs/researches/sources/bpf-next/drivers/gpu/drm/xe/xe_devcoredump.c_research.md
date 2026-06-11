# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_devcoredump.c

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_devcoredump.c`
- Purpose: captures and exposes first-failure Xe crash snapshots through Linux `devcoredump`, plus an ASCII85 blob printer utility.
- Important symbols/configuration: `xe_devcoredump()`, `xe_devcoredump_init()`, deferred worker `xe_devcoredump_deferred_snap_work()`, chunked read path `xe_devcoredump_read()`, snapshot formatter `__xe_devcoredump_read()`, timeout `XE_COREDUMP_TIMEOUT_JIFFIES`, chunk limit `XE_DEVCOREDUMP_CHUNK_MAX`, `xe_print_blob_ascii85()`.
- Dependencies: devcoredump core, PM runtime, forcewake, GuC log/CT/capture, exec queue/job/vm snapshot helpers, DRM printer/coredump iterators.
- Integration role: records a structured “snapshot at hang” before recovery/reset mutates device state, then publishes it through sysfs-backed devcoredump nodes.
- Risks: only the first hang is captured until userspace/kernel releases the dump; snapshotting mixes immediate and deferred capture because some paths cannot safely allocate during signaling; large dumps rely on chunk regeneration instead of one giant allocation.
- Study notes: the snapshot lifecycle is: mark captured -> capture minimal crash state synchronously -> queue deferred capture/work -> publish via devcoredump -> free on timeout or userspace release.
