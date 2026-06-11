# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_devcoredump_types.h

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_devcoredump_types.h`
- Purpose: defines the in-memory snapshot and live devcoredump container structures.
- Important symbols/configuration: `struct xe_devcoredump_snapshot` stores timestamps, process metadata, GT pointer, deferred work, GuC/exec queue/job/HW engine/VM snapshots, matched capture node, and human-readable read buffer metadata; `struct xe_devcoredump` wraps lock/captured flag/snapshot.
- Dependencies: ktime, mutex, engine-count/type definitions, multiple snapshot type forward references.
- Integration role: shared state between crash-time capture, deferred filling, userspace reads, and final cleanup.
- Risks: snapshot contains many optional pointers that must be individually freed/reset; read-buffer state is mutable across chunked reads and must remain serialized by the lock.
- Study notes: this file is the schema for what a Xe crash dump actually preserves.
