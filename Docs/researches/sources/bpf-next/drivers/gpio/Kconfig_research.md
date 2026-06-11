# Research: sources/bpf-next/drivers/gpio/Kconfig

Source group: `group-001307-5ca02c59bb3f`
Grouped report: `Docs/researches/groups/group-001307-5ca02c59bb3f_research.md`

## `sources/bpf-next/drivers/gpio/Kconfig`
- Purpose: top-level Kconfig for GPIO infrastructure and drivers, defining the core GPIO library, ABI options, shared helpers, and a very large menu of bus- and platform-specific GPIO drivers.
- Key configuration symbols: `GPIOLIB` is the main enable; supporting infrastructure includes `GPIOLIB_IRQCHIP`, `GPIO_CDEV`, `GPIO_CDEV_V1`, `GPIO_SYSFS`, `GPIO_SHARED`, `GPIO_GENERIC`, and `GPIO_REGMAP`; `GPIOLIB_FASTPATH_LIMIT` tunes stack-vs-heap buffering behavior.
- Integration role: this file is the selection hub that ties GPIO drivers to generic kernel subsystems such as IRQ domains, regmap, configfs, ACPI/OF enumeration, and auxiliary bus support.
- Organization: drivers are grouped by transport or integration model, including MMIO, port-mapped I/O, I2C/SPI/USB expanders, MFD-backed GPIO blocks, PCI GPIO expanders, virtual drivers, and debugging/test utilities.
- ABI and policy notes: the file explicitly marks sysfs GPIO as legacy/deprecated and defaults the character-device ABI on; it also gates many options with `COMPILE_TEST`, architecture symbols, or helper selects like `GPIO_GENERIC`.
- Risks/study notes: this is a dependency-dense configuration surface where defaults and `select` chains can materially change kernel size and subsystem coupling; the comments around deprecated ABI paths and helper symbols are important for understanding intended migration and maintenance direction.
