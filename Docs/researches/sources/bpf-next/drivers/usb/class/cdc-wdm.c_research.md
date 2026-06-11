# Research: sources/bpf-next/drivers/usb/class/cdc-wdm.c

Source group: `group-003401-9454a23e155f`
Grouped report: `Docs/researches/groups/group-003401-9454a23e155f_research.md`

## `sources/bpf-next/drivers/usb/class/cdc-wdm.c`
Purpose: USB CDC WDM driver exposing device-management/control channels as `cdc-wdm*` chardevs, with optional WWAN-core integration.

Important symbols/configuration:
- State bits: `WDM_IN_USE`, `WDM_DISCONNECTING`, `WDM_READ`, `WDM_RESPONDING`, `WDM_SUSPENDING`, `WDM_RESETTING`, `WDM_OVERFLOW`, `WDM_WWAN_IN_USE`, etc.
- Core object: `struct wdm_device`.
- I/O callbacks: `wdm_out_callback`, `wdm_in_callback`, `wdm_int_callback`.
- File ops: `wdm_read`, `wdm_write`, `wdm_poll`, `wdm_fsync`, `wdm_flush`, `wdm_ioctl`, `wdm_open/release`.
- URB/work helpers: `service_outstanding_interrupt`, `wdm_rxwork`, `service_interrupt_work`, `poison_urbs`.
- Integration APIs: `usb_cdc_wdm_register()` exports WDM as a subdriver for other USB drivers.
- Optional WWAN bridge under `CONFIG_WWAN`: `wdm_wwan_port_*`, `wdm_wwan_init/deinit/rx`.

Dependencies/integration:
- Uses CDC control requests (`SEND_ENCAPSULATED_COMMAND`, `GET_ENCAPSULATED_RESPONSE`), a class chardev, and optionally the WWAN framework.
- `wdm_probe()` binds directly to DMM subclass interfaces; `usb_cdc_wdm_register()` allows reuse without owning the interface.

Risks:
- Heavily state-machine driven with concurrent URB callbacks, workqueues, file ops, reset/suspend, and optional WWAN ownership.
- Response assembly handles overflow by flagging `WDM_OVERFLOW`; partial data and error timing can affect userspace semantics.
- Shared legacy chardev vs WWAN mode is mutually exclusive and enforced via `WDM_WWAN_IN_USE`.

Study notes:
- Unlike `cdc-acm`, this is a control-channel driver, not a tty driver.
- The key pattern is interrupt notification triggering a control read URB; actual payloads arrive via EP0 control transfers, not bulk endpoints.
- `usb_cdc_wdm_register()` is important ABI surface for composite modem drivers.
