# Research: sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-abx500.h

Source group: `group-003013-eeaf4aa4ebee`
Grouped report: `Docs/researches/groups/group-003013-eeaf4aa4ebee_research.md`

## `sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-abx500.h`
- Purpose: shared descriptor/header for the ABx500 pinctrl stack.
- Important symbols: enums for mux modes and pull settings, `struct abx500_function`, `struct abx500_pingroup`, `struct alternate_functions`, `struct abx500_gpio_irq_cluster`, `struct abx500_pinrange`, `struct abx500_pinctrl_soc_data`, plus helper macros like `ALTERNATE_FUNCTIONS`, `GPIO_IRQ_CLUSTER`, and `ABX500_PINRANGE`.
- Dependencies/config: conditional declarations/stubs for `abx500_pinctrl_ab8500_init()` and `abx500_pinctrl_ab8505_init()` depend on `CONFIG_PINCTRL_AB8500` / `CONFIG_PINCTRL_AB8505`.
- Integration role: this is the contract between the common implementation in `pinctrl-abx500.c` and chip-specific data files.
- Risks: pin numbers and GPIO offsets are intentionally not the same as gpiochip callback offsets, so consumers must be careful with the 1-based numbering convention embedded in these descriptors.
- Study notes: `alternate_functions` is the core abstraction for this stack; unlike MVEBU’s direct mux values, ABx500 needs per-pin bit-position metadata plus per-mode encoded values.
