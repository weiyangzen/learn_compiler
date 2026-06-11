# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ishtp-hid.h

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp-hid.h`
- Purpose: shared protocol/header definitions for the ISHTP HID client/glue pair.
- Important symbols: command constants like `HOSTIF_GET_REPORT_DESCRIPTOR`, message layouts (`hostif_msg_hdr`, `hostif_msg`, `report_list`), `MAX_HID_DEVICES`, and the two key runtime structs `struct ishtp_cl_data` and `struct ishtp_hid_data`.
- Integration role: defines the in-memory contract between `ishtp-hid-client.c` and `ishtp-hid.c`.
- Dependencies: device model/HID/ISHTP client types from public kernel headers.
- Risks: fixed arrays sized by `MAX_HID_DEVICES` cap enumeration and require careful bounds discipline in the client code.
- Study notes: read this first before studying either HID source file; it names the protocol and the shared state machine fields.
