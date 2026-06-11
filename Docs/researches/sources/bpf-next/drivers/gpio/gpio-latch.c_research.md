# Research: sources/bpf-next/drivers/gpio/gpio-latch.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-latch.c`
- Purpose: virtual GPIO output expander implemented by replaying a shadow bitmap through a set of data GPIOs and per-latch clock GPIOs.
- Important symbols/configuration: `gpio_latch_set_unlocked()` updates shadow bits for one latch-width slice, drives all `latched` lines, waits `setup-duration-ns`, toggles one `clk` GPIO, then waits `clock-duration-ns`; locking is mutex or spinlock depending on `gpiod_cansleep()` for underlying lines.
- Dependencies/integration: OF platform driver (`gpio-latch`); requires `clk` and `latched` GPIO arrays plus optional timing properties.
- Risks/study notes: no readback path and `get_direction()` always reports output; delays are capped at `DURATION_NS_MAX` to remain atomic-safe, so hardware needing longer timings is unsupported; every single line update rewrites all latched inputs of the selected latch.
