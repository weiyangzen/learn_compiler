# Research: sources/bpf-next/include/dt-bindings/gpio/msc313-gpio.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/gpio/msc313-gpio.h`
Purpose: GPIO IDs for MSC313-family and SSD20xD SoCs; symbols: sequential base-and-offset families like `MSC313_GPIO_FUART_*`, `SSD20XD_GPIO_TTL*`, `SSD20XD_GPIO_GPIO*`; deps: none; role: DT constants for pin-capable peripheral groups; risk/study note: derived macros reduce drift, but the two SoC families define separate incompatible namespaces in one header.
