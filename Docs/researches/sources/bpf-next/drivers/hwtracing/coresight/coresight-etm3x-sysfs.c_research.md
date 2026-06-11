# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-etm3x-sysfs.c

Source group: `group-001902-6cd675dfe77f`
Grouped report: `Docs/researches/groups/group-001902-6cd675dfe77f_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm3x-sysfs.c`
- Purpose: sysfs control surface for ETM3.x configuration and register inspection.
- Important symbols: `DEVICE_ATTR_*` handlers for mode bits, trigger/enable events, FIFO level, address comparators, counters, sequencer, context ID filtering, sync frequency, timestamp event, `traceid`, and `cpu`.
- Dependencies: `struct etm_drvdata`/`etm_config` from `coresight-etm.h`, runtime PM, PID namespace checks, CoreSight helper macros for management-register exposure.
- Integration role: edits the same `drvdata->config` that `etm_enable_hw()` later programs into hardware for sysfs sessions.
- Safety checks: comparator indices and types are validated; range comparators must use even indices; context-ID operations are blocked outside the initial PID namespace to avoid confusing/leaky namespace-visible PIDs.
- Runtime reads: some attributes read cached config when tracing is disabled and live hardware when enabled, e.g. `cntr_val` and `seq_curr_state`.
- Risks: many store paths update config fields directly without runtime hardware programming; users must understand they are staging config for the next enable, not necessarily changing live hardware. Mixed use of plain `sprintf()` and locking discipline is older-style kernel sysfs code.
- Study notes: the `mgmt` attribute group exposes selected raw ETM registers for inspection, complementing the higher-level config attributes.
