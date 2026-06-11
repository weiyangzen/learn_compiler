# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-lynxpoint.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-lynxpoint.c`
Purpose: Older Lynxpoint-specific Intel GPIO/pinctrl implementation with its own register model, not the newer `pinctrl-intel.c` MMIO core.

Important symbols/configuration: uses IO-port mapped bitmaps (`LP_ACPI_OWNED`, `LP_IRQ2IOXAPIC`, `LP_INT_STAT`, `LP_INT_ENABLE`) plus per-pin `LP_CONFIG1/2`; helper `lp_gpio_reg()` computes either bitmap-register or per-pin offsets; custom pinctrl/pinmux/pinconf/gpio/irq ops handle Lynxpoint semantics. Integration role: ACPI IDs `INT33C7`/`INT3437`, driver name `lp_gpio`; still reuses generic Intel group/function helpers and `intel_gpio_add_pin_ranges()`, but not `intel_pinctrl_probe()`. Dependencies: `pinctrl-intel.h` types, gpiolib irqchip helpers, ACPI. Risks/study notes: this code forcibly reconfigures pins into GPIO mode and warns on firmware bugs; ACPI ownership and IOxAPIC redirection are separate concepts and both matter. `lp_irq_mask()`/`lp_irq_unmask()` are empty because enable/disable do the real work, which is unusual but intentional.
