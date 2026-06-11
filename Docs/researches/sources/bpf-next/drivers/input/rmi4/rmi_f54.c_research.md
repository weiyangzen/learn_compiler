# Research: sources/bpf-next/drivers/input/rmi4/rmi_f54.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_f54.c`
- Purpose: RMI Function 54 diagnostic imaging driver exposing touch sensor matrix reports as a V4L2 capture device.
- Important symbols: report type enum and names, `struct f54_data`, `rmi_f54_request_report()`, `rmi_f54_get_report_size()`, `rmi_f54_work()` for asynchronous polling, and the V4L2/vb2 ops tables.
- Dependencies: RMI read/write APIs, delayed work/completions, V4L2 core, videobuf2, optional F55-provided electrode overrides via `rmi_driver_data`.
- Integration role: non-input diagnostic path for raw/baseline/delta sensor imaging; it deliberately disables its IRQ bit in `config()` and polls command completion instead.
- Risks: `rmi_f54_set_input()` always programs `bytesperline/sizeimage` as 16-bit wide even for 8-bit reports; the workqueue loop relies on firmware clearing `F54_GET_REPORT`; report acquisition serializes on internal mutexes and may block user reads for up to timeout.
- Study notes: this is effectively a mini camera driver over RMI. Focus on the request/poll/read-fifo sequence and on how report types map to V4L2 formats.
