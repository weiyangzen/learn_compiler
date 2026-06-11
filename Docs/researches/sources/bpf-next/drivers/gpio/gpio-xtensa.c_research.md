# Research: sources/bpf-next/drivers/gpio/gpio-xtensa.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-xtensa.c`
- Purpose: GPIO driver for the Xtensa LX4 GPIO32 coprocessor extension, exposing separate input-only (`impwire`) and output-only (`expstate`) chips.
- Important symbols/config: GPIO access is done with Xtensa-specific instructions (`read_impwire`, `rur.expstate`, `wrmsk_expstate`) after temporarily enabling coprocessor access through `CPENABLE`.
- Dependencies: Xtensa architecture support, optional coprocessor presence (`XCHAL_HAVE_CP`), platform device created by the driver itself at init time.
- Integration role: `xtensa_gpio_init()` registers a synthetic platform device and then the platform driver; probe registers two global gpiochips directly with `gpiochip_add_data()`.
- Risks/study notes: file explicitly states SMP incompatibility; no removal path for the statically registered gpiochips; chips are global/static objects, not per-device allocations.
