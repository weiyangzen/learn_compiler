# Research: sources/bpf-next/drivers/hid/hid-uclogic-core.c

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-uclogic-core.c`
Purpose: main runtime driver for UC-Logic-derived tablets, combining parameter discovery, report-descriptor replacement, raw report rewriting, input remapping, and resume reinitialization.

Important symbols/configuration: `uclogic_inrange_timeout()` synthesizes pen-out-of-range events for hardware that never sends them; `uclogic_report_fixup()` swaps in a generated descriptor from `drvdata`; `uclogic_input_mapping()` remaps oversized keypad button ranges and can suppress invalid pen usages; `uclogic_input_configured()` names sub-devices and disables `EV_MSC` on touch-ring inputs; `uclogic_raw_event()` dispatches to `uclogic_exec_event_hook()`, `uclogic_raw_event_pen()`, and `uclogic_raw_event_frame()` to rewrite incoming bytes in place.

Dependencies/integration: centered on `struct uclogic_params` produced by `hid-uclogic-params.c`; depends on `usbhid` and timer/work infrastructure; forces `HID_QUIRK_MULTI_INPUT` and `HID_QUIRK_HIDINPUT_FORCE` so userspace sees separate pad/pen nodes.

Risks: much behavior depends on byte offsets and device-specific descriptor synthesis; raw event rewriting mutates reports in place and relies on accurate report IDs/subreport tables; reconnect/event-hook logic is asynchronous; duplicate `MODULE_DESCRIPTION` appears at file end. Study notes: this is the execution half of the UC-Logic stack; read it together with `hid-uclogic-params.*` and `hid-uclogic-rdesc.*`.
