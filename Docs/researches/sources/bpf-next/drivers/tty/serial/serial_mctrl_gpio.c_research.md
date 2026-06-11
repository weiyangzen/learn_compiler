# Research: sources/bpf-next/drivers/tty/serial/serial_mctrl_gpio.c

Source group: `group-003387-bb41c80e4280`
Grouped report: `Docs/researches/groups/group-003387-bb41c80e4280_research.md`

## `sources/bpf-next/drivers/tty/serial/serial_mctrl_gpio.c`
- Purpose: reusable helper layer for mapping modem-control lines (`CTS/DSR/DCD/RNG/RTS/DTR`) onto GPIOs, including IRQ-driven change detection for input lines.
- Important symbols/configuration: `struct mctrl_gpios`; static `mctrl_gpios_desc[]` mapping names, `TIOCM_*` bits, and GPIO directions; public helpers `mctrl_gpio_set/get/get_outputs/init/enable_ms/disable_ms_*`.
- Key mechanics: output GPIOs are updated in bulk with `gpiod_set_array_value()`. Input GPIOs can request IRQs on both edges; the shared handler updates cached modem state and calls `uart_handle_dcd_change()` / `uart_handle_cts_change()` under `port->lock`.
- Dependencies: gpiolib consumer API, IRQ core, serial core modem helpers, device properties.
- Integration role: lets UART drivers offload GPIO-backed modem control instead of implementing bespoke GPIO + IRQ logic.
- Risks: IRQ mode and driver-native modem-status handling must not both act on the same lines; `gpiod_get_value()` is used directly, so callers need suitable GPIO context assumptions; naming/property presence controls discovery one line at a time.
- Study notes: the split between `init_noauto()` and `init()` matters: the former only acquires GPIOs, the latter also wires IRQ handling.
