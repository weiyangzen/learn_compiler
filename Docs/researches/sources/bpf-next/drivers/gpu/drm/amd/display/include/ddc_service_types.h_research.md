# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/ddc_service_types.h

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/ddc_service_types.h`
- Purpose: DDC/AUX service type definitions and sink-capability schema.
- Important symbols/configuration: declares converter/device IDs, PSR-SU force capability constant, DDC result/service enums, `display_sink_capability`, and `av_sync_data`.
- Dependencies/integration/risk/study notes: depends on display dongle, transaction, signal, and color-depth enums from other headers. Study note: this file links low-level DDC/AUX discovery to higher-level policy through a single capability struct carrying both stream and link-side properties.
