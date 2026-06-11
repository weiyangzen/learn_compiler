# Research: sources/bpf-next/drivers/hid/hid-vrc2.c

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-vrc2.c`
Purpose: fixes the report descriptor of the VRC-2 car controller and ignores a bogus secondary interface.

Important symbols/configuration: local VID/PID definitions avoid polluting `hid-ids.h`; `vrc2_rdesc_fixed[]` defines a simple 2-axis joystick descriptor; `vrc2_report_fixup()` always swaps to that descriptor and logs it; `vrc2_probe()` rejects interfaces with original descriptor size `23`, then does normal parse/start.

Dependencies/integration: report-fixup driver with a custom probe guard for dual-endpoint hardware behavior.

Risks: fixup is unconditional for accepted interfaces, so it assumes all non-bogus endpoints on this VID/PID share the same packet format; secondary-interface detection via `dev_rsize == 23` is heuristic. Study notes: useful example of local VID/PID scoping plus interface filtering before HID startup.
