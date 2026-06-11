# Research: sources/bpf-next/tools/perf/pmu-events/arch/common/common/legacy-hardware.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/common/common/legacy-hardware.json`
Defines generic legacy perf hardware aliases such as `cpu-cycles`, `instructions`, `cache-misses`, `branches`, `branch-misses`, and frontend/backend stalled cycles via `LegacyConfigCode`. Important symbols are alias pairs (`cpu-cycles`/`cycles`, `branches`/`branch-instructions`, `stalled-cycles-*`/`idle-cycles-*`) and the small integer codes matching legacy `PERF_COUNT_HW_*` space. Dependencies are the perf userspace/kernel ABI for legacy hardware event types. Integration role is the compatibility layer that keeps old perf names working independent of architecture-specific JSON directories. Risks are the descriptions themselves warning that semantics vary by CPU, especially cache references/misses and stall counters. Study note: this file is ABI-facing more than microarchitecture-facing.
