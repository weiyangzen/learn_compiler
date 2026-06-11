# Research: sources/bpf-next/drivers/media/usb/as102/as102_usb_drv.c

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/as102/as102_usb_drv.c`
- Purpose: USB transport implementation for AS102. It probes USB IDs, allocates coherent stream buffers/URBs, performs control/bulk transfers, exposes a minor device, and bridges into DVB registration.
- Important symbols: `as102_usb_driver`, `as102_priv_ops`, `as102_usb_xfer_cmd()`, `as102_send_ep1()`, `as102_read_ep2()`, `as102_alloc_usb_stream_buffer()`, and `as102_urb_stream_irq()`.
- Dependencies/integration: exports `as102_usb_driver` used by `module_usb_driver(as102_usb_driver)` in `as102_drv.c`; provides the concrete bus ops consumed by command and firmware layers.
- Risks: stream URBs resubmit themselves while `streaming` is nonzero, so counter integrity is critical. Probe error handling is split across `failed`, `failed_stream`, and `failed_dvb`; resource ownership is subtle. The class driver/minor interface seems mostly for lifetime management, not richer userspace I/O.
- Study notes: transport uses USB control endpoint for commands and bulk endpoint 2 for TS data. `as102_device_names` and `as102_elna_cfg` must stay aligned with `as102_usb_id_table`.
