# Research: sources/bpf-next/drivers/hid/surface-hid/surface_hid.c

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/surface-hid/surface_hid.c`
Purpose: SSAM transport driver for generic Surface HID devices on newer models. It implements descriptor/report RPCs over SSAM and forwards input events into the HID core.

Important symbols/configuration: `struct surface_hid_buffer_slice`, command IDs in `enum surface_hid_cid`, descriptor fetcher `ssam_hid_get_descriptor()`, raw report helpers, event callback `ssam_hid_event_fn()`, and driver probe/remove.

Dependencies: SSAM controller/device APIs plus shared abstractions from [`surface_hid_core.h`](#). It relies on `ssam_retry()` request helpers and `hid_input_report()`.

Integration role: transport-specific backend plugged into `surface_hid_device_add()`. Probe populates `surface_hid_device.ops`, notifier routing, and SSAM identity, then delegates HID registration to the common core.

Risks: descriptor fetching is chunked with a fixed 0x76 payload because that matches Windows behavior; if firmware changes slice sizing expectations, this path is sensitive. `ssam_hid_set_raw_report()` overwrites `buf[0]` with the report ID, so callers must provide a writable buffer with report ID space reserved.

Study notes: the buffer-slice protocol is the key detail here. The loop updates `offset`/`length` from firmware-provided values and explicitly rejects out-of-range responses with `-EPROTO`.
