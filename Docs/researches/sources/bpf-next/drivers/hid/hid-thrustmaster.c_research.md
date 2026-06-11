# Research: sources/bpf-next/drivers/hid/hid-thrustmaster.c

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-thrustmaster.c`
Purpose: HID-side bootstrap driver for certain Thrustmaster wheels that initially enumerate as a generic FFB wheel; it identifies the real wheel model over USB control transfer and sends a wheel-specific mode-switch request to unlock full functionality.

Important symbols/configuration: `tm_wheel_info` and `tm_wheels_infos[]` map model IDs to switch values and names; `tm_wheel_response` models the vendor response to request `73`; `model_request` and `change_request` are the two control requests; `thrustmaster_interrupts()` sends a hardcoded interrupt sequence (`setup_arr`) to avoid a T300RS init crash; probe disables generic HID FF via `HID_CONNECT_DEFAULT & ~HID_CONNECT_FF`.

Dependencies/integration: uses HID core plus raw USB control/interrupt APIs (`usb_fill_control_urb`, `usb_interrupt_msg`, `usb_submit_urb`). The driver binds only `0x044f:0xb65d` and relies on async URB callbacks (`thrustmaster_model_handler`, `thrustmaster_change_handler`) to finish init.

Risks: behavior is heavily reverse-engineered and partially speculative; matching uses a fixed `tm_wheels_infos_length` instead of `ARRAY_SIZE`; one URB is reused for both model query and mode switch; comments note protocol violations and unsupported TMX multi-packet switching. Study notes: this is a good example of a HID driver that primarily exists to perform vendor USB bring-up rather than steady-state input handling.
