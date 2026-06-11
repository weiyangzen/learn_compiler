# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_perf_types.h

Source group: `group-001691-8902e8071aac`
Grouped report: `Docs/researches/groups/group-001691-8902e8071aac_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_perf_types.h`
- Purpose: type definitions for the i915 perf subsystem: OA config/state objects, stream state, per-generation ops tables, OA register-group descriptors, and per-GT grouping.
- Important symbols: `struct i915_perf_stream` is the core runtime object; `struct i915_oa_ops` abstracts generation-specific callbacks; `struct i915_perf_group` binds engines to an OA register block/type; `struct i915_perf` holds global metrics IDR, format mask, ratelimit state, and selected ops.
- Configuration details: `enum oa_type` distinguishes `TYPE_OAG` vs `TYPE_OAM`; `struct i915_oa_format` carries report `format`, `size`, `type`, and header width; `FORMAT_MASK_SIZE` sizes the supported-format bitmap.
- Dependencies/integration: includes engine, SSEU, uncore, waitqueue, hrtimer, sysfs, and UAPI perf/query types; nearly every function in `i915_perf.c` manipulates one of these structures.
- Risks: object lifetime is nontrivial: `i915_oa_config` mixes `kref` and `rcu_head`, streams hold GGTT mappings, wait queues, timers, and pinned contexts. `i915_perf_stream.oa_buffer` comments describe concurrency expectations that readers/writers must obey.
- Study notes: start here to understand subsystem shape before reading `i915_perf.c`; the comments on `i915_perf_stream_ops`, `i915_perf_stream`, and `i915_oa_ops` are a compact architectural map.
