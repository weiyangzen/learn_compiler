# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ishtp-fw-loader.c

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp-fw-loader.c`
- Purpose: ISHTP client driver that loads main ISH firmware from the host via a shim loader protocol.
- Important symbols: loader command enums, packed loader message structs, `struct response_info`, `struct ishtp_cl_data`, and the three-stage flow `ish_query_loader_prop()` -> transfer (`ish_fw_xfer_*`) -> `ish_fw_start()`.
- Integration role: registers as an ISHTP client by GUID, establishes a transport connection, requests the platform-specific firmware image, and optionally resets/retries on recoverable failures.
- Dependencies: ISHTP client API, firmware loader API, DMA/coherent allocation, cache flushing, device property `firmware-name`.
- Risks: synchronous request/response flow depends on `response` shared state and workqueue ordering. Retry logic may reset the whole ISH subsystem; direct-DMA path assumes cacheline-aligned firmware loader limits and correct firmware support.
- Study notes: the code explicitly supports two transport modes: standard ISHTP chunking and a special direct-DMA download path for large images.
