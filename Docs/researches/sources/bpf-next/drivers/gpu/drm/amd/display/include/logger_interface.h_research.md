# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/logger_interface.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/logger_interface.h`
Purpose: logger-facing helper declarations and convenience macros for DAL/DC logging.

Important symbols/configuration: trace helpers (`update_surface_trace`, `post_surface_trace`, `context_clock_trace`), one-shot not-implemented macro `DAL_LOGGER_NOT_IMPL`, connector/event/performance macros, and display stats wrappers.

Dependencies/integration: includes `logger_types.h`; depends on `DRM_WARN`, `dm_get_timestamp`, `dc->debug.performance_trace`, and external logging functions (`dm_dtn_log_*`).

Risks: many macros rely on ambient identifiers (`dc_ctx`, `dc`, `log_ctx`, `DC_LOGGER`) existing in scope; this is convenient but brittle.

Study notes: use this together with `logger_types.h`; most logic is macro indirection into DRM logging categories.
