# Research: sources/bpf-next/drivers/gpio/gpio-graniterapids.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-graniterapids.c`
Intel Granite Rapids-D vGPIO platform driver exposing 128 ACPI-described pins from pad configuration space plus a shared status/enable interrupt block. `gnr_gpio` enforces host ownership on request, blocks writes to read-only locked pads via `ro_bitmap`, saves unlocked pad config across suspend, and supports only rising-edge or level-high child IRQ types because the controller cannot do falling/low/both in the visible API. Study notes: GPIO direction/value semantics are directly derived from pad DW bits, and IRQ usability additionally depends on a non-zero `INTSEL` field already programmed in hardware.
