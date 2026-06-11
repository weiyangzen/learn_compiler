# Research: sources/bpf-next/drivers/hid/hid-uclogic-params.h

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-uclogic-params.h`
Purpose: shared ABI/header for UC-Logic parameter discovery and raw-event rewriting state.

Important symbols/configuration: quirk bits `UCLOGIC_MOUSE_FRAME_QUIRK` and `UCLOGIC_BATTERY_QUIRK`; enums for pen in-range mode and frame type; declarative structs `uclogic_params_pen`, `uclogic_params_frame`, `uclogic_raw_event_hook`, `uclogic_params`, and `uclogic_drvdata`; exported APIs `uclogic_params_init()`, `uclogic_params_get_desc()`, `uclogic_params_cleanup()`, `uclogic_params_hid_dbg()`.

Dependencies/integration: consumed by both the runtime core and KUnit tests; embeds Linux HID, USB, list, timer/input-facing metadata via `uclogic_drvdata`.

Risks: semantics depend heavily on comments, especially which fields are valid only when IDs/non-NULL pointers are present; `frame_list[3]` and `subreport_list[3]` cap extensibility unless struct definitions change. Study notes: read the comments closely; they define the contract between probe-time parameter synthesis and runtime event transformation.
