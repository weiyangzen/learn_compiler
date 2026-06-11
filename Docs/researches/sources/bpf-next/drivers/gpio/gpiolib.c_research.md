# Research: sources/bpf-next/drivers/gpio/gpiolib.c

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib.c`
Core GPIO subsystem implementation: it owns global chip/device registration (`gpio_devices`, `gpio_bus_type`, `gpio_ida`, char-dev setup), descriptor lookup/conversion APIs, request/free/configure paths, firmware/platform lookup, array fastpaths, hog handling, pinctrl integration, IRQ-chip plumbing, and debugfs init. Important mechanics are SRCU-protected `gpio_device`/`gpio_chip` lifetimes, descriptor flags, deprecated global-number compatibility (`GPIO_DYNAMIC_BASE`), and callback normalization that turns unexpected positive driver returns into `-EBADE`; main dependencies are ACPI/OF/software-node helpers, sysfs/cdev backends, pinctrl, IRQ core, and tracepoints. Integration role is “everything above/below GPIO providers and consumers”; main risks are hot-unplug races around unsafe/deprecated chip-pointer access, delicate flag/accounting transitions for open-drain/shared/IRQ lines, and complex fallback paths in `gpiod_find_and_request()` and array batching. Study notes: trace `gpiochip_add_data_with_key()`, `gpiod_request()/gpiod_configure_flags()`, `gpiod_get/set_array_value_complex()`, and `gpiochip_add_irqchip()` first.
