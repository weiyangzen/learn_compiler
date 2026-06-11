# Research: sources/bpf-next/include/linux/platform_data/gpio-omap.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/gpio-omap.h`
- Register and platform-data definitions for OMAP GPIO/MPUIO banks across multiple SoC generations.
- Important symbols: extensive register offset macros for OMAP1/7xx/16xx/24xx/4, `OMAP_MAX_GPIO_LINES`, `struct omap_gpio_reg_offs`, and `struct omap_gpio_platform_data`.
- Dependencies: IO/platform-device headers outside assembly.
- Integration role: lets a generic OMAP GPIO driver select the right register map and bank behavior per SoC/bank, including wakeup, debounce, context-loss, and MPUIO special cases.
- Risks/study notes: this header carries a lot of SoC-generation variation; using the wrong `regs` table or bank flags will corrupt register access patterns. `irqenable_inv` shows some banks invert enable semantics, another easy integration trap.
