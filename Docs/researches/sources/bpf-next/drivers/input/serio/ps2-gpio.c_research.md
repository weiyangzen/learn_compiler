# Research: sources/bpf-next/drivers/input/serio/ps2-gpio.c

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/ps2-gpio.c`
Purpose: bit-banged PS/2 serio driver using two GPIOs and an interrupt source, supporting RX and optional host-to-device TX.  
Important symbols/configuration: timing constants derived from PS/2 clock bounds; `ps2_gpio_data` tracks RX/TX bit state and timestamps; `ps2_gpio_irq_rx()` and `ps2_gpio_irq_tx()` implement protocol state machines; `write-enable` device property toggles transmit support.  
Dependencies/integration: platform/of driver using GPIO descriptors, one IRQ, workqueue-delayed TX start, completions, and serio core.  
Risks/study notes: timing assumptions are strict and depend on non-sleeping GPIOs plus hard IRQ delivery; error recovery retransmits with `PS2_CMD_RESEND`; because RX/TX share one IRQ-driven state machine, this file is the most timing-sensitive transport in the set.
