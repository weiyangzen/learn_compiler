# Research: sources/bpf-next/drivers/gpio/gpio-ftgpio010.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-ftgpio010.c`
Faraday FTGPIO010/Gemini/MOXA RT GPIO driver with `gpio_generic_chip`, chained interrupt handling, and optional debounce based on a shared prescaler clock. IRQ programming uses `GPIO_INT_TYPE`, `GPIO_INT_LEVEL`, and `GPIO_INT_BOTH_EDGE`; probe also clears all pending/enabled interrupts and disables debounce state before registering the chip. Important study note: the debounce prescaler is controller-global, so one line can lock in a single debounce period and later conflicting requests return `-ENOTSUPP`.
