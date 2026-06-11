# Research: sources/bpf-next/drivers/pwm/pwm-loongson.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-loongson.c`
- Purpose: Loongson PWM driver with OF and ACPI support for a simple duty/period/control register block.
- Important symbols/config: `pwm_loongson_config()` converts ns to 32-bit cycle counts using cached `clk_rate`; optional clock support falls back to `LOONGSON_PWM_FREQ_DEFAULT` for ACPI-only cases; `chip->atomic = true`.
- Dependencies/integration: one MMIO resource, optional enabled clock, ACPI ID `LOON0006`, suspend/resume hooks that require the PWM to be off.
- Risks/study notes: if clock rate is unavailable from hardware, all timings depend on the 50 MHz default; suspend rejects active PWM with `-EBUSY`.
