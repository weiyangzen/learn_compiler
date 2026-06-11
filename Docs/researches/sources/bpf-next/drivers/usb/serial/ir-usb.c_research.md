# Research: sources/bpf-next/drivers/usb/serial/ir-usb.c

Source group: `group-003453-49278706e13f`
Grouped report: `Docs/researches/groups/group-003453-49278706e13f_research.md`

## `sources/bpf-next/drivers/usb/serial/ir-usb.c`
- Purpose: exposes USB IrDA dongles as “dumb serial” devices rather than a full IrDA stack, using the USB IrDA framing/header rules for send/receive and speed changes.
- Important symbols/configuration:
  - Globals: `buffer_size`, `xbof`, and runtime globals `ir_baud`, `ir_xbof`, `ir_add_bof`.
  - Device matching includes both specific dongles and generic `USB_CLASS_APP_SPEC`/`USB_SUBCLASS_IRDA`.
  - `irda_usb_find_class_desc()` fetches the class descriptor via `USB_REQ_CS_IRDA_GET_CLASS_DESC`.
  - `ir_startup()` reads supported baud rates and additional BOF capability.
  - `ir_write()` prepends a one-byte IrDA outbound header (`ir_xbof | ir_baud`) and uses a single write URB slot.
  - `ir_process_read_urb()` strips the first header byte, tracks baud indication, and pushes remaining payload to tty.
  - `ir_set_termios()` maps tty speeds to `USB_IRDA_LS_*`, computes BOF encoding, preserves only hardware-supported termios bits, and sends a 1-byte “empty” packet to change speed.
  - Custom init/exit functions let `buffer_size` override default bulk buffer sizes before registration.
- Dependencies:
  - USB IrDA class definitions from `<linux/usb/irda.h>`.
  - usb-serial core write/read URB management.
- Integration role:
  - Bridges tty serial semantics onto the packetized USB IrDA protocol by translating per-packet headers and line-speed changes.
- Risks:
  - Uses global runtime state (`ir_baud`, `ir_xbof`, `ir_add_bof`) for all devices, so the driver is not per-device isolated.
  - Supported baud negotiation is only logged; `ir_set_termios()` does not verify requested speed against descriptor capabilities.
  - Only one write URB bit is used; throughput and concurrency are intentionally minimal.
- Study notes:
  - The key ABI detail is the mandatory first byte on every TX and RX packet.
  - This driver is serial-over-IrDA framing, not a full IrDA transport implementation.
