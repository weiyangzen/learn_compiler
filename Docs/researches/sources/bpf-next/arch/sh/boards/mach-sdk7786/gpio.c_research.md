# Research: sources/bpf-next/arch/sh/boards/mach-sdk7786/gpio.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-sdk7786/gpio.c`
Purpose: expose FPGA `USRGPIR` bits as Linux GPIO inputs. Important symbols: `usrgpir_gpio_chip` with only input/get operations, `usrgpir_gpio_setup()` registering the chip, and `usrgpir_gpio_get()` reading `USRGPIR`. Dependencies/integration: requires `sdk7786_fpga_init()` to have established register access, and only builds with `CONFIG_GPIOLIB`. Risks/study: this is read-only GPIO; there is no direction/output path because the underlying register is treated as inputs only.
