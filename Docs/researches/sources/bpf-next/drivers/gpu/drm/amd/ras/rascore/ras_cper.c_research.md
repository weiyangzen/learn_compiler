# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_cper.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_cper.c`
Purpose: builds CPER records from `ras_log_info` batches for runtime, fatal, and RMA error reporting. Important symbols: `ras_cper_generate_cper`, `fill_section_hdr`, `fill_section_descriptor`, `cper_generate_runtime_record`, `cper_generate_fatal_record`; depends on `ras_log_ring` data, `ras_core_get_device_system_info`, and CPER layout/types from `ras_cper.h`; risks: assumes every trace in a batch shares `trace_list[0]->event`, unrecognized events only warn, and fatal records are emitted as repeated single-section CPER entries rather than one multi-section record.
