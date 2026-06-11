# Research: sources/bpf-next/drivers/i2c/busses/i2c-pasemi-platform.c

Source group: `group-001913-655e0b181407`
Grouped report: `Docs/researches/groups/group-001913-655e0b181407_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-pasemi-platform.c`
- Purpose: platform glue for Apple/PA Semi SMBus controllers; allocates `pasemi_platform_i2c_data`, maps MMIO, enables the reference clock, computes `smbus.clk_div`, then hands off to shared logic through `pasemi_i2c_common_probe()`.
- Important symbols/config: `pasemi_platform_i2c_calc_clk_div()` derives divider from `clk_get_rate()/16/frequency` and rejects out-of-range `<4` or `>0xff`; probe reads DT `clock-frequency` with fallback to `I2C_MAX_STANDARD_MODE_FREQ`; compatibles are `"apple,t8103-i2c"` and `"apple,i2c"`.
- Dependencies/integration/risks: depends on `"i2c-pasemi-core.h"` for `struct pasemi_smbus`, `pasemi_i2c_common_probe()`, and `pasemi_irq_handler`; IRQ setup is best-effort, because failure to request IRQ does not fail probe and just leaves polling/common behavior via `use_irq` unset; remove path is empty and relies on devm-managed cleanup.
