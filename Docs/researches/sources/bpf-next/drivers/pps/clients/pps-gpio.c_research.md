# Research: sources/bpf-next/drivers/pps/clients/pps-gpio.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/clients/pps-gpio.c`
Purpose: PPS source driver using a GPIO interrupt, with optional echo output pulse. Important symbols: `struct pps_gpio_device_data`, `pps_gpio_irq_handler()`, `pps_gpio_echo()`, `pps_gpio_setup()`, `get_irqf_trigger_flags()`, and `pps_gpio_probe()/remove()`.

Dependencies/integration: relies on gpiod consumer APIs, firmware/device properties (`assert-falling-edge`, `echo-active-ms`), platform devices, timers for echo deassert, and PPS core registration via `pps_register_source()`/`pps_event()`. Risks/study notes: `capture_clear` exists in state but is never populated from firmware in the visible code, so clear-edge support looks dormant unless set elsewhere; IRQ edge interpretation depends on reading GPIO level at interrupt time, which can be sensitive to signal width/bounce; remove unconditionally sets echo pin low.
