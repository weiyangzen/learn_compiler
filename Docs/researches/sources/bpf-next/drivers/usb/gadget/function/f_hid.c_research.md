# Research: sources/bpf-next/drivers/usb/gadget/function/f_hid.c

Source group: `group-003415-9878d97e1fef`
Grouped report: `Docs/researches/groups/group-003415-9878d97e1fef_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_hid.c`

Purpose: implements a USB HID gadget function with a userspace character device interface (`hidg*`). Userspace can send input reports to the host, receive output reports either via interrupt OUT or `SET_REPORT`, and participate in `GET_REPORT` handling.

- Important symbols and configuration:
  - `struct f_hidg` is the per-function runtime object: HID descriptor config, endpoint pointers, char-device state, read/write queues, pending requests, GET_REPORT workqueue, and cached report list.
  - Two receive modes exist:
    - `use_out_ep=true`: host output arrives on an interrupt OUT endpoint and userspace reads via `f_hidg_intout_read()`.
    - `use_out_ep=false`: host output arrives via control `SET_REPORT` and userspace reads via `f_hidg_ssreport_read()`.
  - `f_hidg_write()` sends userspace reports to the host through the IN interrupt endpoint, serializing with `write_pending`.
  - `hidg_setup()` handles HID class requests: `GET_REPORT`, `GET_PROTOCOL`, `GET_IDLE`, `SET_REPORT`, `SET_PROTOCOL`, `SET_IDLE`, plus HID/report descriptor fetches.
  - `get_report_workqueue_handler()` implements delayed `GET_REPORT` servicing: it first checks cached reports, otherwise wakes userspace and waits up to `GET_REPORT_TIMEOUT_MS`.
  - Configfs attributes (`subclass`, `protocol`, `no_out_endpoint`, `report_length`, `interval`, `report_desc`, `dev`) configure instances before bind.

- Dependencies and integration role:
  - Depends on USB composite/HID APIs, cdev/class/IDA infrastructure, waitqueues/workqueues, and `uapi/linux/usb/g_hid.h`.
  - `hidg_alloc_inst()` obtains a minor and ensures global HID gadget character-device registration through `ghid_setup()`.
  - `hidg_bind()` allocates `ep0` request state for GET_REPORT, gets interface/string IDs, autoconfigures endpoints, patches speed descriptors, assigns them to the function, creates the workqueue, and publishes the char device.
  - `DECLARE_USB_FUNCTION_INIT(hid, ...)` exposes this as a configfs/composite USB function.

- Risks:
  - Descriptor templates (`hidg_interface_desc`, endpoint descriptors, `hidg_desc`) are file-global mutable statics rewritten in `hidg_bind()`. Multiple HID instances binding concurrently could overwrite shared descriptor state.
  - GET_REPORT behavior is subtle: stale cached reports can be reused after timeout; userspace responsiveness affects control transfer behavior.
  - Lifetime synchronization around `get_req`, `write_pending`, `disabled`, and endpoint disable paths is delicate.
  - `report_list` persists report entries by report ID and is only appended/updated here; readers should check upper-layer expectations around memory growth and teardown.

- Study notes:
  - Trace by use case:
    - host reads interrupt IN report: userspace `write()` -> `f_hidg_write()` -> `usb_ep_queue()`.
    - host sends output report: interrupt OUT completion or `SET_REPORT` -> userspace `read()`.
    - host asks `GET_REPORT`: `hidg_setup()` stores request metadata -> workqueue -> optional ioctl/userspace response -> ep0 reply.
  - Configfs mutability is blocked once `opts->refcnt` is nonzero, so most runtime behavior is fixed at bind time.
