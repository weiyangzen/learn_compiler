# Research: sources/bpf-next/drivers/hid/surface-hid/surface_hid_core.c

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/surface-hid/surface_hid_core.c`
Purpose: common HID-layer glue for Surface SSAM transports. It validates descriptors, allocates/registers `hid_device`, implements the `hid_ll_driver`, and provides PM helpers.

Important symbols/configuration: `surface_hid_load_hid_descriptor()`, `surface_hid_load_device_attributes()`, HID ll-driver callbacks (`surface_hid_start/stop/parse/raw_request`), `surface_hid_device_add()`, `surface_hid_device_destroy()`, and `surface_hid_pm_ops`.

Dependencies: generic HID core, SSAM controller notifier APIs, and data contracts from [`surface_hid_core.h`](#).

Integration role: shared registration path for both generic Surface HID and legacy Surface keyboard drivers. Transport backends only need to supply descriptor/report ops and event notifier wiring.

Risks: `surface_hid_raw_request()` supports only output-report set and feature-report get/set; other HID request combinations return `-EIO`, so unsupported report types must be handled by upper layers. Hot-remove checks are scattered across descriptor/report paths and must stay consistent with SSAM device lifetimes.

Study notes: the descriptor sanity checks are strict and a good starting point for debugging firmware mismatches. PM methods simply proxy to generic HID suspend/resume/reset_resume helpers.
