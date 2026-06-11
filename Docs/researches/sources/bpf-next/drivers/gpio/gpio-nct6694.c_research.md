# Research: sources/bpf-next/drivers/gpio/gpio-nct6694.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-nct6694.c`
USB-backed GPIO child driver for the Nuvoton NCT6694 MFD, exposing one 8-pin group per platform device and using `nct6694_read_msg()`/`nct6694_write_msg()` against the parent USB command transport. Key state lives in `struct nct6694_gpio_data` (`group`, cached trigger bytes, two mutexes), with register offsets such as `NCT6694_GPO_DIR`, `NCT6694_GPI_DATA`, and `NCT6694_GPI_{FALLING,RISING}` driving direction/value/IRQ behavior; probe allocates a group with `ida_alloc()`, maps the parent IRQ domain, and installs a threaded shared IRQ that fans out nested GPIO IRQs. Integration is through the gpiolib `gpio_chip` plus `gpio_irq_chip`, but notable risks are visible: `can_sleep` is set `false` even though every GPIO op uses mutexes and USB messaging, `irq_set_type()` only ORs trigger bits and never clears prior edge configuration, and IRQ trigger register writes ignore return codes.
