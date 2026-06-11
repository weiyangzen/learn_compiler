# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_encoder.c

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_encoder.c`
Contains generic encoder utilities shared across output types: delayed link-check work setup/queue/flush, global HPD block/unblock helpers, suspend/shutdown iteration over all encoders, and `intel_dig_port_alloc()`. Integration is broad because many encoder classes reuse these helpers; main risk is lifecycle ordering around modeset locks and post-lock `suspend_complete`/`shutdown_complete` callbacks.
