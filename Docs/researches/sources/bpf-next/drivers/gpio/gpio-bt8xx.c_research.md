# Research: sources/bpf-next/drivers/gpio/gpio-bt8xx.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-bt8xx.c`
PCI GPIO driver that repurposes Brooktree BT8xx framegrabber GPIO pins as a 24-line `gpio_chip`. Important symbols are `bt8xxgpio`, `BT8XXGPIO_NR_GPIOS`, the `bgread/bgwrite` MMIO helpers, and suspend/resume state (`saved_outen`, `saved_data`); integration is via `pci_driver`, direct BAR0 mapping, and the external `bt848.h` register definitions. Risks/study notes: no IRQ support, GPIO numbering can be forced by the `gpiobase` module parameter, and the code assumes exclusive ownership of the BT8xx GPIO-related registers while disabling the device interrupts up front.
