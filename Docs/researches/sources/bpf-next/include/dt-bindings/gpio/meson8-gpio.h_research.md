# Research: sources/bpf-next/include/dt-bindings/gpio/meson8-gpio.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/gpio/meson8-gpio.h`
Purpose: Meson8 GPIO IDs over two chips; symbols: first chip spans `GPIOX/Y/DV/H/Z/CARD/BOOT`, second chip spans `GPIOAO_*`, `GPIO_BSD_EN`, `GPIO_TEST_N`; deps: none; role: DT constants for legacy Meson8 controllers; risk/study note: boot/card banks are placed into one linear namespace per chip, so bank boundaries matter when auditing IDs.
