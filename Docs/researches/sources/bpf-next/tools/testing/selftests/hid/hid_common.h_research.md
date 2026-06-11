# Research: sources/bpf-next/tools/testing/selftests/hid/hid_common.h

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/hid_common.h`
- Purpose: shared C test support for UHID/HIDRAW/HID-BPF tests, providing a report descriptor, UHID device lifecycle, event thread, sysfs discovery of HID IDs/hidraw nodes, and synchronization for output reports.
- Important symbols/config: `struct uhid_device`, global `rdesc` and `feature_data`, `setup_uhid()`, `uhid_start_listener()`, `get_hid_id()`, `open_hidraw()`, plus mutex/cond pairs `uhid_started_*` and `uhid_output_*`.
- Integration/risk/study: this header is the glue between userspace tests and kernel-created hidraw/UHID devices. Notable risk: `uhid_start_listener()` passes a stack `struct uhid_thread_args` to a new thread and relies on the thread consuming it before the function returns; that works only because the caller blocks on `UHID_START`, but it is still a fragile pattern worth scrutinizing.
