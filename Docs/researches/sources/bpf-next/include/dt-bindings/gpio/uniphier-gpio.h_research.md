# Research: sources/bpf-next/include/dt-bindings/gpio/uniphier-gpio.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/gpio/uniphier-gpio.h`
Purpose: Uniphier GPIO/IRQ arithmetic helpers; symbols: `UNIPHIER_GPIO_LINES_PER_BANK`, `UNIPHIER_GPIO_IRQ_OFFSET`, `UNIPHIER_GPIO_PORT(bank,line)`, `UNIPHIER_GPIO_IRQ(n)`; deps: none; role: DTS encoding of banked GPIOs and their derived IRQ numbers; risk/study note: IRQ offset hardcodes `15` banks, so this is binding ABI, not a tunable.
