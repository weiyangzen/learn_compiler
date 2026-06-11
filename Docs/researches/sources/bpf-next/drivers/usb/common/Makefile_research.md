# Research: sources/bpf-next/drivers/usb/common/Makefile

Source group: `group-003402-9d0a4aa93531`
Grouped report: `Docs/researches/groups/group-003402-9d0a4aa93531_research.md`

## `sources/bpf-next/drivers/usb/common/Makefile`
- Purpose: build wiring for the shared USB-common directory.
- Important symbols/config: `usb-common.o` is composite from `common.o`, plus `debug.o` under `CONFIG_TRACING` and `led.o` under `CONFIG_USB_LED_TRIG`; separate objects are built for `usb-conn-gpio.o`, `usb-otg-fsm.o`, and `ulpi.o`.
- Dependencies: keyed directly off Kconfig symbols from `drivers/usb/common/Kconfig` and `drivers/usb/core/Kconfig`.
- Integration role: defines which helper code ends up in the core `usb-common` object versus standalone modules/drivers.
- Study notes: useful when tracing symbol ownership; e.g. `usb_decode_ctrl()` only exists when tracing support pulls in `debug.o`.
