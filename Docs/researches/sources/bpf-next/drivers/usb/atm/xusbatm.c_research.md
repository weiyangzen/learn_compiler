# Research: sources/bpf-next/drivers/usb/atm/xusbatm.c

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/usb/atm/xusbatm.c`
- Purpose: generic “dumb” `usbatm` wrapper for USB DSL modems initialized in userspace, configured entirely through module parameters.
- Important symbols: parameter arrays `vendor`, `product`, `rx_endpoint`, `tx_endpoint`, `rx_padding`, `tx_padding`, `rx_altsetting`, `tx_altsetting`; `xusbatm_find_intf()`, `xusbatm_bind()/unbind()`, `xusbatm_init()`.
- Dependencies/integration: constructs up to `XUSBATM_DRIVERS_MAX` synthetic `usb_device_id` and `usbatm_driver` entries at module init, then hands matching devices to `usbatm_usb_probe()`.
- Risks/study notes: correctness depends on matching parameter-array lengths and accurate endpoint/altsetting values from userspace; MAC/ESI is randomized because the driver has no device-specific control plane; interface claiming/release is manual.
