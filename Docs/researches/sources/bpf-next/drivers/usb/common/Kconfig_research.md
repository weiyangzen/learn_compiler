# Research: sources/bpf-next/drivers/usb/common/Kconfig

Source group: `group-003402-9d0a4aa93531`
Grouped report: `Docs/researches/groups/group-003402-9d0a4aa93531_research.md`

## `sources/bpf-next/drivers/usb/common/Kconfig`
- Purpose: Kconfig entry point for reusable USB-common helpers and small common-side drivers.
- Important symbols: `USB_COMMON`, `USB_LED_TRIG`, `USB_ULPI_BUS`, and `USB_CONN_GPIO`.
- Dependencies/config: `USB_LED_TRIG` depends on `LEDS_CLASS`, `USB_COMMON`, `LEDS_TRIGGERS`; `USB_ULPI_BUS` selects `USB_COMMON`; `USB_CONN_GPIO` depends on `GPIOLIB` and selects `USB_ROLE_SWITCH` and `POWER_SUPPLY`.
- Integration role: these symbols control which objects from `drivers/usb/common/Makefile` are built and which common facilities become available to USB host/gadget/controller code.
- Risks/study: the file is small but ABI-relevant at build time because symbol selection changes module presence (`ulpi`, `usb-conn-gpio.ko`) and indirectly the exported helper surface.
