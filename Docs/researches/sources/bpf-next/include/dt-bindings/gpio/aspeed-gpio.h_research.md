# Research: sources/bpf-next/include/dt-bindings/gpio/aspeed-gpio.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/gpio/aspeed-gpio.h`
Purpose: Aspeed DT GPIO cell-0 naming; symbols: `ASPEED_GPIO_PORT_A..AC` plus `ASPEED_GPIO(port, offset)` mapping `port * 8 + offset`; deps: includes generic [`gpio.h`](#) flags header; role: DTS-side GPIO specifiers for Aspeed controllers; risk/study note: assumes 8 pins per port and does no offset validation.
