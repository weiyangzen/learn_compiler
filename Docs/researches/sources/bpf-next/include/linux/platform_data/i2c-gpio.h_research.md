# Research: sources/bpf-next/include/linux/platform_data/i2c-gpio.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/i2c-gpio.h`
- Platform-data for the bit-banged `i2c-gpio` adapter.
- Important symbols: `struct i2c_gpio_platform_data` with timing (`udelay`, `timeout`) and electrical/drive-mode flags for SDA/SCL.
- Integration role: board code describes whether pins are open-drain, output-only, or missing pull-ups so the software I2C implementation can drive/read lines correctly.
- Risks/study notes: the comments make it clear some flags intentionally model non-compliant buses. Electrical semantics directly affect correctness, especially when output-only pins are paired with clock stretching.
