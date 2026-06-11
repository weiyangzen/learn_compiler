# Research: sources/bpf-next/drivers/video/fbdev/via/via-gpio.h

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via-gpio.h`
Purpose: minimal public interface for GPIO subdriver lifecycle. Important symbols: `viafb_gpio_init()`, `viafb_gpio_exit()`. Dependencies/integration: included by `via-core.c` for subsystem bring-up/teardown. Risks/study notes: no functional API beyond registration hooks.
