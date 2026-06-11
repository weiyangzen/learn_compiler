# Research: sources/bpf-next/drivers/usb/class/usblp.c

Source group: `group-003401-9454a23e155f`
Grouped report: `Docs/researches/groups/group-003401-9454a23e155f_research.md`

## `sources/bpf-next/drivers/usb/class/usblp.c`
Purpose: USB printer class driver exposing printer interfaces as `lp*` character devices with protocol selection, reads/writes, status polling, and IEEE 1284 device ID access.

Important symbols/configuration:
- Core object: `struct usblp`.
- Protocol/ioctl support: `LPIOC_GET_DEVICE_ID`, `LPIOC_GET_PROTOCOLS`, `LPIOC_SET_PROTOCOL`, `LPIOC_HP_SET_CHANNEL`, `LPIOC_SOFT_RESET`, old `LPGETSTATUS`/`LPABORT`.
- Protocol discovery/selection: `usblp_select_alts`, `usblp_set_protocol`.
- Data path: `usblp_submit_read`, `usblp_bulk_read`, `usblp_bulk_write`, `usblp_read`, `usblp_write`.
- Control path: `usblp_ctrl_msg`, `usblp_read_status`, `usblp_get_id`, `usblp_reset`, `usblp_hp_channel_change_request`.
- Quirk handling: `quirk_printers`, `USBLP_QUIRK_BIDIR`, `USBLP_QUIRK_USB_INIT`, `USBLP_QUIRK_BAD_CLASS`.
- Module parameter: `proto_bias` influences default protocol choice.

Dependencies/integration:
- Integrates with USB printer class descriptors, class chardev registration, sysfs attribute `ieee1284_id`, and autosuspend.
- Uses alternate interface settings to switch among printer protocols 1/1, 1/2, 1/3.

Risks:
- Open/close and disconnect handling is old-style and mutex-heavy; URB cleanup relies on anchored URBs and `present/used` flags.
- Bidirectional behavior is intentionally disabled for known broken printers; protocol selection materially changes endpoint topology.
- Userspace-visible semantics depend on blocking waits and partial-write handling; `O_NONBLOCK` requires poll/select-aware callers.

Study notes:
- The driver treats printer protocols as alternate settings, not separate interfaces.
- `proto_bias` and ioctl-based protocol switching are central if a device supports multiple printer transports.
- Device ID caching includes raw IEEE 1284 length bytes in the internal buffer; sysfs strips them by printing from `+2`.
