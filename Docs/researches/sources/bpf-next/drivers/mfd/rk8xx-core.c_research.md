# Research: sources/bpf-next/drivers/mfd/rk8xx-core.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/rk8xx-core.c`
- Purpose: shared MFD core for multiple Rockchip PMICs (`RK801/805/806/808/816/817/818/809`), centralizing pre-init register programming, IRQ-chip setup, child lists, and system power/restart hooks.
- Important symbols/config: per-variant child `mfd_cell` arrays, per-variant `rk808_reg_data` pre-init tables, and multiple `regmap_irq_chip` descriptions reflecting different interrupt layouts; exported helpers are `rk8xx_probe()`, `rk8xx_shutdown()`, `rk8xx_suspend()`, and `rk8xx_resume()`.
- Dependencies: regmap, regmap-irq, MFD core, sys-off handlers, and many register/IRQ macros from `<linux/mfd/rk808.h>`.
- Integration role: `rk8xx_probe()` selects variant-specific IRQ chip, pre-init sequence, and children; requires a parent IRQ; installs regmap IRQ support, applies all pre-init writes, registers children using the IRQ domain, and optionally installs poweroff/restart sys-off handlers for boards declaring PMIC power control.
- Risks: the pre-init tables contain many hard-coded magic values, especially for RK817 codec setup, so variant mismatch is dangerous; poweroff/restart behavior is variant-specific and silently unsupported on others; `RK806` reset-mode programming depends on a DT property interpreted directly through `FIELD_PREP`.
- Study notes: this file is the architectural center of the RK8xx family; bus-specific frontends only need to supply a regmap, variant ID, and IRQ before calling `rk8xx_probe()`.
