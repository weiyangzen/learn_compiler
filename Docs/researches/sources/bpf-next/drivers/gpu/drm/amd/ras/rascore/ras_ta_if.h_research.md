# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_ta_if.h

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_ta_if.h`
Purpose: host/TA wire-protocol definitions for RAS TA commands, statuses, block/error enums, and shared request/response payloads. Important symbols: `enum ras_ta_cmd_id`, `enum ras_ta_status`, `enum ras_ta_block`, `struct ras_ta_trigger_error_input`, `struct ras_ta_query_address_*`, `struct ras_ta_cmd`; depends on stable field ordering and fixed reserve-pad sizes; integration role is the ABI contract consumed by PSP command marshalling and TA firmware; risk: `RAS_TA_HOST_IF_VER` is fixed at `0`, so version mismatches are fatal and payload size is effectively pinned by the 256-word reserve pads.
