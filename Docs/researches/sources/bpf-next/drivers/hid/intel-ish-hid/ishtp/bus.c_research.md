# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/bus.c

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/bus.c`
- Purpose: ISHTP core bus and message-routing layer. It manages client device registration, driver matching, reset fanout, event delivery, and framed message send/receive above the IPC backend.
- Important symbols: `ishtp_recv()`, `ishtp_send_msg()`, `ishtp_bus_new_client()`, `ishtp_bus_remove_all_clients()`, `ishtp_reset_handler()`, `ishtp_reset_compl_handler()`, and the custom `bus_type ishtp_cl_bus_type`.
- Integration role: this is the middle layer between hardware IPC (`ipc.c`) and higher-level ISHTP client drivers like HID and firmware loader.
- Dependencies: device model, workqueues, GUID matching, HBM/client helpers, and the backend `dev->ops`.
- Risks: `ishtp_device_ready` is a global bus-wide readiness gate, so registration order matters. `reference_count` is a plain integer rather than a kernel refcount type. Warm-reset vs full-remove behavior is subtle and intertwined with pending work.
- Study notes: understand three object types separately: `ishtp_device` (transport instance), `ishtp_cl_device` (bus-visible child device), and `ishtp_cl` (connected client channel).
