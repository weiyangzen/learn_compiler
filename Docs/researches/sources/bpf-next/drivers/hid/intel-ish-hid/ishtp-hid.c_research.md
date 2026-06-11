# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ishtp-hid.c

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp-hid.c`
- Purpose: HID ll_driver glue that presents ISH-exposed devices to Linux HID core.
- Important symbols: `ishtp_hid_ll_driver`, `ishtp_raw_request()`, `ishtp_hid_request()`, `ishtp_wait_for_response()`, `ishtp_hid_probe()`, and `ishtp_hid_remove()`.
- Integration role: consumes descriptors gathered by `ishtp-hid-client.c`, allocates `struct hid_device`, and translates HID core requests into ISHTP client protocol calls.
- Dependencies: HID core plus helper functions from `ishtp-hid-client.c`.
- Risks: `ishtp_wait_for_response()` references `client_data` in trace calls without defining it in the visible code, which would be a compile-time bug unless hidden by macro behavior elsewhere. Request/response completion also relies on wakeups from the client transport side.
- Study notes: this file is intentionally thin; almost all device discovery and transport semantics live in the companion client file.
