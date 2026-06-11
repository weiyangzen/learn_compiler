# Research: sources/bpf-next/drivers/hid/usbhid/usbkbd.c

Source group: `group-001872-3576bdbbf8a8`
Grouped report: `Docs/researches/groups/group-001872-3576bdbbf8a8_research.md`

## `sources/bpf-next/drivers/hid/usbhid/usbkbd.c`
Purpose: simple USB HID Boot Protocol keyboard driver that bypasses generic HID parsing and reports keyboard input/LED state through the input subsystem.

Important symbols/configuration: `usb_kbd_keycode[256]` maps boot scancodes to Linux keycodes. `struct usb_kbd` stores IRQ/LED URBs, old/new 8-byte boot reports, LED state, DMA buffers, and naming strings. `usb_kbd_irq()` decodes modifier bits and 6-key rollover slots, `usb_kbd_event()`/`usb_kbd_led()` manage LED output, and probe/open/close wire the input device and URBs.

Dependencies/integration: Uses the USB input path (`usb_fill_int_urb`, `usb_fill_control_urb`), input core (`input_report_key`, `input_sync`), and HID only for logging/macros. It binds specifically to boot-protocol keyboard interfaces via `USB_INTERFACE_INFO(..., BOOT, KEYBOARD)`.

Risks: Memory allocation cleanup is coarse: `usb_kbd_alloc_mem()` can fail after partial allocation, and `usb_kbd_free_mem()` assumes all members are valid, so safety depends on allocator/free helpers tolerating `NULL`. Input decoding is fixed to the 8-byte boot format and does not handle richer HID keyboards. LED updates are serialized with a spinlock and URB resubmission state, but repeated rapid LED changes may collapse intermediate states by design.

Study notes: This is a compact example of a boot-protocol driver: probe validates a single interrupt-IN endpoint, IRQ handler compares `old` vs `new` reports for releases/presses, and LED output uses a class control request (`0x09`, value `0x200`).
