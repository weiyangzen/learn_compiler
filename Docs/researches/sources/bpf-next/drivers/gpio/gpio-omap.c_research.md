# Research: sources/bpf-next/drivers/gpio/gpio-omap.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-omap.c`
This is a large, full-featured OMAP GPIO bank driver handling GPIO I/O, IRQs, debounce clocking, runtime PM, CPU-cluster idle transitions, context save/restore, and the MPUIO special case. `struct gpio_bank` is the key object, caching register context, usage masks, wake/edge state, debounce state, and function pointers like `set_dataout`; SoC differences come from `omap_gpio_reg_offs` tables (`omap2_gpio_regs`, `omap4_gpio_regs`) and `omap_gpio_platform_data`. Integration spans platform/DT probing, runtime PM, `cpu_pm_register_notifier()`, optional pinctrl configuration, and per-bank IRQ domains; the main risks are complexity and hardware-workaround density, plus a visible correctness smell where `omap_set_gpio_trigger()` passes `gpio` rather than `BIT(gpio)` into `omap_gpio_is_off_wakeup_capable()`, which suggests a mask/value mix-up in the non-wakeup edge-tracking path.
