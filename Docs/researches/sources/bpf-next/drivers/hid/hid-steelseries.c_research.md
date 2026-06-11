# Research: sources/bpf-next/drivers/hid/hid-steelseries.c

Source group: `group-001866-4202dba8d694`
Grouped report: `Docs/researches/groups/group-001866-4202dba8d694_research.md`

## `sources/bpf-next/drivers/hid/hid-steelseries.c`
- Purpose: two unrelated SteelSeries paths in one file: SRW-S1 wheel descriptor/LED support, and Arctis headset battery polling/status tracking.
- Key pieces: `struct steelseries_device` for headset state, optional `struct steelseries_srws1_data` for LEDs, fixed descriptor `steelseries_srws1_rdesc_fixed`, SRW-S1 LED setters, headset battery requests (`arctis_1_battery_request`, `arctis_9_battery_request`), delayed polling, and `steelseries_headset_raw_event()`.
- Dependencies/integration: uses HID raw requests, LEDs, power_supply, delayed work, and USB wireless status updates; probe special-cases SRW-S1, otherwise opens the HID device immediately to support periodic battery exchanges.
- Risks/study notes: battery parsing is model-specific and keyed to fixed response shapes; if a response is missing, the code re-queues another poll after `STEELSERIES_HEADSET_BATTERY_TIMEOUT_MS`. The Arctis 9 gate on `steelseries_is_vendor_usage_page()` and the direct `hdev->rdesc` signature checks are intentionally brittle.
