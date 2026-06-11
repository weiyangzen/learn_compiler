# Research: sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-gpio.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-gpio.c`
- Purpose: GPIO and IRQ controller for MCU-backed signals on Turris Omnia, including compatibility logic for old and new MCU interrupt APIs.
- Important symbols: `omnia_gpios[]` is the core GPIO capability table; `omnia_gpio_*` methods implement direction/get/set/multi-set; `omnia_mcu_irq_chip` plus `omnia_irq_*` functions manage nested IRQ delivery; `front_button_mode` sysfs attribute controls MCU-vs-CPU button handling.
- Dependencies/config: gpiolib, IRQ domains, devm helpers, workqueue, MCU interface definitions and feature bits.
- Integration role: exposes dozens of board-specific control/status lines and converts MCU interrupt packets into Linux nested IRQs.
- Risks: behavior diverges sharply by `OMNIA_FEAT_NEW_INT_API`; old firmware requires status-word diffing and emulated button release via delayed work; capability masking is table-driven and easy to misread.
- Study notes: the most important design artifact is the mapping table plus interrupt-byte interleave/deinterleave helpers, which encode the MCU wire protocol.
