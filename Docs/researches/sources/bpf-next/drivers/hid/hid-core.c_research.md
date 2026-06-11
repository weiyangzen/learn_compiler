# Research: sources/bpf-next/drivers/hid/hid-core.c

Source group: `group-001857-5fabc1ce81d8`
Grouped report: `Docs/researches/groups/group-001857-5fabc1ce81d8_research.md`

## `sources/bpf-next/drivers/hid/hid-core.c`
- Purpose: Core HID bus and parser implementation: report-descriptor scanning/parsing, report/field allocation, event dispatch, bus matching/probing, raw requests, sysfs exposure, and driver registration.
- Important symbols/config: module param `ignore_special_drivers`; parser helpers (`fetch_item`, `hid_parser_global/local/main`, `hid_scan_report`, `hid_open_report`); report/event helpers (`hid_register_report`, `hid_set_field`, `hid_find_field`, `hid_input_report`, `hid_report_raw_event`); bus lifecycle (`hid_add_device`, `hid_connect`, `hid_hw_start/open/close`, `__hid_register_driver`).
- Dependencies: input, hidraw, hiddev, debug, power-management hooks, BPF integration points (`dispatch_hid_bpf_*`, `call_hid_bpf_rdesc_fixup`, `hid_bpf_*`), plus lower-level transport `ll_driver` callbacks.
- Integration role: every device flows through this file: bus driver parses original descriptor, group scanning chooses special-vs-generic matching, matched driver may fix up and reopen the descriptor, then input/raw/hidraw/hiddev listeners and driver callbacks process reports.
- Risks/study notes: this file mixes permissive scan-time parsing with stricter open-time parsing; driver callbacks can short-circuit raw/input processing via return codes; report ordering and resolution-multiplier logic are nontrivial and worth tracing when debugging unexpected event order or axis scaling.
