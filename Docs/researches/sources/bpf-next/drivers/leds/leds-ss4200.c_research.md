# Research: sources/bpf-next/drivers/leds/leds-ss4200.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-ss4200.c`
Purpose: legacy Intel SS4200-E / related NAS LED driver built on direct ICH7 LPC GPIO register access.

Important symbols/configuration: DMI whitelist plus `nodetect` module parameter gate loading; `nasgpio_leds[]` enumerates 10 LEDs mapped to ICH7 GPIO bits; `nasgpio_led_set_brightness()` updates both blink and level registers under `nasgpio_gpio_lock`. A custom sysfs `blink` attribute is added per LED.

Dependencies/integration: PCI driver for specific ICH7 LPC IDs, direct I/O port access (`inl/outl`), DMI matching, and LED core registration during module init rather than from a platform device.

Risks/study notes: this file is heavily global-state based (`nas_gpio_io_base`, `nas_gpio_pci_dev`, static LED table) and assumes one compatible machine. Error handling is old-style in places (`status = -1`), and the driver relies on BIOS/register state conventions not abstracted anywhere else.
