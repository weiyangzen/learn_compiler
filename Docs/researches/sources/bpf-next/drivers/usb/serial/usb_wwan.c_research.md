# Research: sources/bpf-next/drivers/usb/serial/usb_wwan.c

Source group: `group-003457-fc869dd70d99`
Grouped report: `Docs/researches/groups/group-003457-fc869dd70d99_research.md`

## `sources/bpf-next/drivers/usb/serial/usb_wwan.c`
- Purpose: shared implementation for GSM/WWAN usb-serial devices that need multiple RX/TX URBs, CDC-style DTR/RTS signaling, suspend queuing, and better throughput than the generic single-URB model.
- Important symbols: `usb_wwan_send_setup()` issues CDC `SET_CONTROL_LINE_STATE`; `usb_wwan_write()` stripes writes across `N_OUT_URB` buffers and anchors delayed URBs while suspended; `usb_wwan_open()/close()` manage multiple RX URBs and runtime-PM open-port accounting.
- Dependencies/integration: depends on `usb-wwan.h` private structs, tty flip buffers, runtime PM, and usb-serial port hooks. Drivers using this helper typically supply family-specific probe/setups but delegate common port behavior here.
- PM/concurrency: `usb_wwan_intf_private.susp_lock` protects suspend state, `in_flight`, and `open_ports`; delayed writes are replayed in `usb_wwan_resume()`.
- Risks: the file contains explicit locking caveats (`FIXME`) around cached modem-control state and `chars_in_buffer()` visibility. Writes may forcibly unlink an apparently stuck URB after 10 seconds, which is pragmatic but can lose context.
- Study notes: compare with `sierra.c`; this is the generalized WWAN pattern extracted into shared code.
