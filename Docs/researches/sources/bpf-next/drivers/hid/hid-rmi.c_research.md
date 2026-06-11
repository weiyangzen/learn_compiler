# Research: sources/bpf-next/drivers/hid/hid-rmi.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-rmi.c`
Purpose: HID transport bridge for RMI4 touch devices. It detects whether a HID device exposes the vendor reports needed for RMI, then translates HID feature/input/output reports into `rmi_transport_dev` read/write/reset operations and attention IRQ delivery.

Important symbols/configuration: `struct rmi_data` holds page state, report buffers, waitqueue, transport object, fake IRQ domain, and flags; `rmi_hid_read_block()`/`rmi_hid_write_block()` implement paged register access; `rmi_set_mode()` switches the device into attention-report mode; `rmi_raw_event()` demuxes read-data vs ATTN reports; `rmi_input_mapping()` suppresses generic HID input exposure for RMI collections; `rmi_probe()` validates report IDs `0x0f/0x0c/0x09`, allocates buffers, sets `HID_QUIRK_NO_INIT_REPORTS|HID_QUIRK_NO_INPUT_SYNC`, and registers the transport after input setup. Dependencies include HID, RMI core APIs, PM hooks, waitqueues, workqueues, IRQ domains, and input sync control.

Integration role and risks: this is the core adapter between HID transport and the generic RMI subsystem, including suspend/resume and synthetic IRQ handling. Risks are concurrency and protocol sensitivity: page switching is mutexed, reads depend on asynchronous report completion and retry timeouts, raw-event filtering assumes exact report IDs and sizes, and the global mutable `rmi_hid_pdata` is modified at probe time for physical-button devices.

Study notes: the important flow is `probe -> parse report capabilities -> hid_hw_start -> input_configured -> set RMI mode/page -> register transport`, and then `raw_event` becomes the data plane. The fake IRQ domain plus `generic_handle_irq()` is the key bridge into rmi-core.
