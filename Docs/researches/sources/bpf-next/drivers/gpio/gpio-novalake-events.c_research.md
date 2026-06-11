# Research: sources/bpf-next/drivers/gpio/gpio-novalake-events.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-novalake-events.c`
This driver exposes Intel Nova Lake ACPI GPE blocks as GPIO-signaled interrupts and also calls an ACPI `_DSM` (`nvl_gpe_dsm_guid`) to tell firmware that “exposed GPIO interrupt mode” is supported. `struct nvl_gpio` holds the `gpio_chip`, byte-addressed I/O base, raw spinlock, and block size; probe validates the I/O resource size, maps it, installs a shared parent IRQ, registers a GPIO/IRQ domain, and finally invokes `nvl_acpi_enable_gpe_mode()`. Integration is ACPI-centric (`INTC1114`) and byte-wise over GPE status/enable registers, but the visible implementation has sharp edges: `nvl_gpio_irq()` loops over `blk_size` bytes rather than the status-half of the block, which appears to overrun the logical pin space, and `irq_set_type()` accepts broad edge/level masks without strong validation.
