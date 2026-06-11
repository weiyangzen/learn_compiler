# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/amd_sfh_hid.c

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/amd_sfh_hid.c`
Implements the HID low-level driver wrapper used by SFH-created sensor devices. `amdtp_hid_parse()` feeds generated report descriptors into HID core, `amdtp_hid_request()` translates GET/SET report requests into SFH client calls, `amdtp_wait_for_response()` waits on a per-device waitqueue, and `amdtp_hid_probe()/amdtp_hid_remove()` allocate/destroy synthetic `struct hid_device` instances. Dependencies are HID LL driver hooks, `amdtp_cl_data`, and wakeup coordination via `request_done[]`. Risk/study point: `amdtp_raw_request()` is a stub returning 0, so only the request/wait path is meaningful here; timeout/error handling depends on correct `cur_hid_dev` bookkeeping in the client layer.
