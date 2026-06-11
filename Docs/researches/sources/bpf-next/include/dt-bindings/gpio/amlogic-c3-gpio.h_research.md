# Research: sources/bpf-next/include/dt-bindings/gpio/amlogic-c3-gpio.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/gpio/amlogic-c3-gpio.h`
Purpose: GPIO line mapping for the Amlogic C3 GPIO controller. Important symbols are banked offsets for `GPIOE`, `GPIOB`, `GPIOC`, `GPIOX`, `GPIOD`, `GPIOA`, and `GPIO_TEST_N`. Dependencies/integration: DT GPIO specifiers and pinctrl references use these constants to target physical lines. Risks/study notes: flat numbering differs completely from T7 despite similar bank names, so headers are not interchangeable across Amlogic families.
