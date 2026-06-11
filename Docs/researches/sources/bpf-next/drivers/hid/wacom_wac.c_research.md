# Research: sources/bpf-next/drivers/hid/wacom_wac.c

Source group: `group-001873-b8db902c8944`
Grouped report: `Docs/researches/groups/group-001873-b8db902c8944_research.md`

## `sources/bpf-next/drivers/hid/wacom_wac.c`
Purpose: core Wacom HID/input translation layer. This file decodes raw report formats for many device families, maps HID usages into Linux input capabilities/events, manages pad/pen/touch/battery state, and publishes the device ID table used for driver binding.

Important symbols/configuration: `touch_arbitration` module param gates pen-vs-touch suppression; per-family IRQ parsers like `wacom_graphire_irq`, `wacom_intuos_irq`, `wacom_tpc_irq`, `wacom_bpt_irq`, `wacom_wireless_irq`, `wacom_remote_irq`; HID-generic path is split into `wacom_wac_usage_mapping`, `wacom_wac_event`, `wacom_wac_report`; setup helpers `wacom_setup_*_input_capabilities`, `wacom_setup_device_quirks`; feature tables `wacom_features_*` encode model geometry, pressure limits, packet lengths, button counts, partner device IDs, and quirks; `wacom_ids[]` binds USB/BT/I2C/PCI Wacom products to those feature records.

Dependencies: internal headers `wacom_wac.h` and `wacom.h`; Linux input/HID/power-supply/timer infrastructure; extensive reliance on `struct wacom_wac`, `struct wacom`, `struct input_dev`, HID report metadata, multitouch helpers, and LED helpers declared elsewhere.

Integration role: this is the behavioral center of the Wacom driver stack. Probe-time code elsewhere selects a `wacom_features_*` entry, then this file configures input devices and later consumes incoming reports to emit Linux input events. The HID-generic path also normalizes vendor-specific usages so newer descriptor-driven devices can share one reporting pipeline.

Risks: state handling is highly temporal and shared across pen/touch/pad paths (`shared->stylus_in_proximity`, `shared->touch_down`, `reporting_data`, `num_contacts_left`), so missed resets can cause stuck prox/buttons; many parsers trust exact packet layouts and lengths, making off-by-one or wrong-device routing dangerous; Bluetooth/frame-unpacking paths maintain derived timestamps and sequence tracking that are easy to regress; legacy compatibility behaviors (`ABS_MISC`, mangled tool IDs, ordered `BTN_TOOL_*` before `MSC_SERIAL`) are subtle but important to userspace.

Study notes: read this in layers: 1. feature tables and `wacom_wac_irq` dispatch, 2. one legacy parser family, 3. HID-generic mapping/event/report flow, 4. capability setup/quirk mutation. The code is mostly a report-decoder/state-machine collection rather than algorithmic logic.
