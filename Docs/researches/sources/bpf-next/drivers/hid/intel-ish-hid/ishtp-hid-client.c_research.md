# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ishtp-hid-client.c

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp-hid-client.c`
- Purpose: ISHTP client-side protocol driver that enumerates HID devices exposed by ISH firmware and exchanges reports/descriptors with them.
- Important symbols: `process_recv()` handles all host interface commands, including enumeration, descriptor fetch, get/set report responses, and published input; `hid_ishtp_set_feature()` and `hid_ishtp_get_report()` send requests upward from HID core glue.
- Integration role: sits between ISHTP bus transport and `ishtp-hid.c`; it creates per-device metadata and forwards reports into HID devices created by the glue layer.
- Dependencies: ISHTP client/bus API, HID core, `ishtp-hid.h` message formats, workqueues, waitqueues.
- Risks: packet parsing is dense and manually offsets through aggregated payloads. `HOSTIF_PUBLISH_INPUT_REPORT_LIST` advances `report` with typed pointer arithmetic (`report += sizeof(*report) + payload_len`), which looks error-prone because scaling is by `struct report`, not bytes.
- Study notes: initialization is synchronous and stateful: enumerate devices, fetch HID descriptor, fetch report descriptor, then call `ishtp_hid_probe()` per device.
