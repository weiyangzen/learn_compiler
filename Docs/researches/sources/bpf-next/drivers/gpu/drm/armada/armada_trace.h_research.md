# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_trace.h

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_trace.h`
- Purpose: tracepoint declarations for Armada IRQs and overlay plane activity.
- Important symbols: `TRACE_EVENT(armada_drm_irq)`, `TRACE_EVENT(armada_ovl_plane_update)`, `TRACE_EVENT(armada_ovl_plane_work)`, plus `TRACE_INCLUDE_PATH ../../drivers/gpu/drm/armada`.
- Dependencies/integration: used by Armada runtime paths such as `armada_overlay_plane_update`; depends on Linux tracepoint infrastructure and forward declarations of DRM object types.
- Risks/study notes: trace payloads use raw pointers rather than stable object IDs, which is fine for kernel tracing but less friendly for post-processing. `TRACE_INCLUDE_PATH` is build-path-sensitive and must match source layout.
