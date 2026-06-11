# Research: sources/bpf-next/drivers/hid/uhid.c

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/uhid.c`
Purpose: user-space HID transport bridge exposed as `/dev/uhid`. It lets userspace create virtual HID devices, feed input reports, receive lifecycle/output events, and handle synchronous GET_REPORT/SET_REPORT round-trips.

Important symbols/configuration: `struct uhid_device`, output ring buffer (`head/tail/outq`), blocking report state (`report_lock`, `report_wait`, `report_running`), worker-based `uhid_device_add_worker()`, HID ll-driver callbacks, compat event unmarshalling, create/destroy/input/report-reply handlers, and character-device file operations.

Dependencies: miscdevice, HID core, input core, wait queues, spinlocks, credentials, compat syscalls, and `linux/uhid.h` event ABI.

Integration role: kernel endpoint for user-space emulated HID devices. The HID core sees a normal `hid_device`; userspace speaks the UHID event protocol over the character device.

Risks: queue depth is fixed at `UHID_BUFSIZE` 32 and overflow drops events with a warning. `UHID_CREATE` is explicitly blocked when credentials differ from `current_cred()` to prevent unsafe dereference of user pointers from privileged contexts. `uhid_char_release()` unconditionally calls `uhid_dev_destroy(uhid)` even when no device was created; that works only if the destroy path tolerates null state.

Study notes: `running` is set before `hid_add_device()` completes so probing drivers can already interact with userspace; failure clears it asynchronously. GET/SET_REPORT handling is serialized via `report_lock` and matched by `(type,id)` to avoid waking the wrong waiter.
