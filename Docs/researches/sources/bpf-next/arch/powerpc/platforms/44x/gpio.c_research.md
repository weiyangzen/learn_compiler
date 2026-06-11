# Research: sources/bpf-next/arch/powerpc/platforms/44x/gpio.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/gpio.c`
Purpose: OF platform GPIO driver for PPC4xx SoCs with 32 GPIOs per controller.
Key symbols/config: `struct ppc4xx_gpio` register layout, `struct ppc4xx_gpio_chip`, `ppc4xx_gpio_get/set/dir_in/dir_out`, OF match `"ibm,ppc4xx-gpio"`.
Dependencies/integration: uses big-endian MMIO helpers, gpiolib `gpio_chip`, OF iomap, and registers at `arch_initcall`.
Risks/study notes: direction code explicitly reprograms mux bits (`OSR/TSR`) based on GPIO index halves; no IRQ support here, and correctness depends on the struct layout matching the hardware block exactly.
