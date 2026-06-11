# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_process.h

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_process.h`
Purpose: event-request and worker-state declarations for the async processor. Important symbols: `struct ras_event_req`, `struct ras_process`; integration role is the queueable payload schema between interrupt producers and the worker thread; study note: `reset`, `pasid`, and `block` travel together so poison-consumption handling can both notify and request a GPU reset.
