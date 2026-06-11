# Research: sources/bpf-next/drivers/gpio/gpio-dln2.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-dln2.c`
GPIO/IRQ driver for the Diolan DLN-2 USB adapter, implemented as command/response transactions over the DLN2 MFD transport. `dln2_gpio` caches output direction in `output_enabled`, exposes debounce through `PIN_CONFIG_INPUT_DEBOUNCE`, and implements IRQ delivery by translating asynchronous `DLN2_GPIO_CONDITION_MET_EV` events into `generic_handle_domain_irq()`. Integration depends on `dln2_transfer*()` APIs and platform event callbacks; risk/study areas are transport latency, software-cached direction/IRQ state, and hardware IRQ enable state only being synchronized on irq bus unlock.
