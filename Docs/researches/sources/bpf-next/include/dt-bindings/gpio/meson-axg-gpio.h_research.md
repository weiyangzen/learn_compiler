# Research: sources/bpf-next/include/dt-bindings/gpio/meson-axg-gpio.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/gpio/meson-axg-gpio.h`
Purpose: Meson AXG GPIO IDs split across two GPIO chips; symbols: AO chip `GPIOAO_*`, `GPIO_TEST_N`, and second-chip `GPIOZ/BOOT/GPIOA/GPIOX/GPIOY`; deps: none; role: DT pin IDs for separate controller instances; risk/study note: both chips restart numbering at `0`, so IDs are only valid relative to the controller node.
