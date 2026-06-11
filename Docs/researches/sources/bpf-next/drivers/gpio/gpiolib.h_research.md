# Research: sources/bpf-next/drivers/gpio/gpiolib.h

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib.h`
Internal header defining the core runtime data model: `struct gpio_device`, `struct gpio_desc`, `struct gpio_array`, label storage, flag bit assignments, logging helpers, iteration macros, and the `gpio_chip_guard` SRCU RAII helper. It depends on consumer/driver GPIO headers, device/cdev/notifier/srcu infrastructure, and exposes the internal contracts used by `gpiolib.c` for request/configure/array operations. Integration role is to pin down lifetime and fastpath invariants; risk centers on heavy flag overloading in `gpio_desc`, implicit SRCU/refcount expectations, and the fact that many helpers assume the caller already holds a valid requested descriptor. Study notes: understand `DEFINE_CLASS(gpio_chip_guard, ...)` and the `GPIOD_FLAG_*` meanings before reading call paths.
