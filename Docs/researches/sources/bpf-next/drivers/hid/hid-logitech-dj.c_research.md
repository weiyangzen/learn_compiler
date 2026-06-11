# Research: sources/bpf-next/drivers/hid/hid-logitech-dj.c

Source group: `group-001862-f5896c2a4a96`
Grouped report: `Docs/researches/groups/group-001862-f5896c2a4a96_research.md`

## `sources/bpf-next/drivers/hid/hid-logitech-dj.c`

- Purpose: multiplexes one Logitech receiver into multiple logical child `hid_device`s, one per paired keyboard/mouse/etc., and routes DJ/HID++ traffic between the physical receiver and those children.
- Important symbols:
  - `enum recvr_type` selects receiver families (`dj`, `hidpp`, `27mhz`, `bluetooth`, Lightspeed variants).
  - `struct dj_receiver_dev` is the shared per-receiver state across multiple USB interfaces: child device table, `kfifo` of pairing work, mode flags, lock, work item.
  - `struct dj_device` is the synthetic child HID device with `reports_supported` bitmask and `device_index`.
  - Descriptor blobs (`kbd_descriptor`, `mse_*`, `hidpp_descriptor`, etc.) are concatenated in `logi_dj_ll_parse()` to synthesize a report descriptor per paired device.
  - `logi_dj_ll_driver` implements the child device low-level transport; `raw_request` rewrites HID++ or LED traffic back to the receiver.
- Dependencies/configuration:
  - Depends on HID core APIs (`hid_allocate_device`, `hid_add_device`, `hid_input_report`, `hid_hw_raw_request`), USB interface numbering, `kfifo`, workqueues, and `hid-ids.h` product IDs.
  - `MAX_RDESC_SIZE`, `NUMBER_OF_HID_REPORTS`, and `hid_reportid_size_map` define descriptor/report ABI assumptions for synthesized children.
- Integration role:
  - `logi_dj_probe()` parses the receiver, filters extra KVM interfaces, groups multiple physical interfaces into one `dj_receiver_dev`, starts hardware IO, switches the receiver into DJ/HID++ notification mode, then queries paired devices.
  - `logi_dj_raw_event()` demuxes incoming packets into DJ notifications, HID++ notifications, or forwarded input reports.
  - Paired/unpaired events are deferred through `notif_fifo` and `delayedwork_callback()` so child device creation/destruction happens outside atomic context.
  - Child devices are assigned `HID_GROUP_LOGITECH_DJ_DEVICE` or `HID_GROUP_LOGITECH_27MHZ_DEVICE`, which lets `hid-logitech-hidpp.c` bind to them later.
- Risks:
  - Concurrency is subtle: receiver state is shared across interfaces, with mixed mutex/spinlock/kref lifetime rules.
  - `kfifo_in()` return values are ignored in queue helpers, so notification loss under pressure is possible.
  - Several paths assume report sizes and report IDs are exact; malformed firmware/KVM behavior falls back to warnings or re-query logic.
  - 27 MHz devices have security caveats surfaced only as warnings; pairing replacement is inferred heuristically from device IDs.
- Study notes:
  - The core pattern is “physical receiver driver creates synthetic children, HID++ driver handles those children.”
  - `WORKITEM_TYPE_UNKNOWN` is the recovery path for missed pairing notifications; it re-queries the receiver and re-enables DJ mode if needed.
  - Bluetooth/Dinovo special handling mostly exists to map built-in touchpads and multi-interface path matching correctly.
