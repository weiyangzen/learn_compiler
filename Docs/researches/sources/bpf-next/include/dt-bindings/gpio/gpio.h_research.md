# Research: sources/bpf-next/include/dt-bindings/gpio/gpio.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/gpio/gpio.h`
Purpose: common GPIO flag bit assignments for DT specifier flag cells; symbols: polarity, single-ended/open-drain, persistence, pull-up/down/disable bits plus composed `GPIO_OPEN_DRAIN`/`GPIO_OPEN_SOURCE`; deps: none; role: shared ABI across many GPIO bindings; risk/study note: these are bitfields, so consumers must combine them rather than treat them as enums.
