# Research: sources/bpf-next/sound/soc/codecs/pcm512x-i2c.c

Source group: `group-004301-01e9aa7af716`
Grouped report: `Docs/researches/groups/group-004301-01e9aa7af716_research.md`

## `sources/bpf-next/sound/soc/codecs/pcm512x-i2c.c`
- I2C transport for PCM512x/PCM514x/TAS575x variants. It clones the shared regmap config, sets the I2C read/write flag masks to `0x80` for auto-increment, then calls the shared probe/remove logic.
- Important symbols: `pcm512x_i2c_probe()`, local `config = pcm512x_regmap`, I2C/OF/ACPI match tables, `pm_ptr(&pcm512x_pm_ops)`.
- Integration note: the only protocol-specific behavior here is the MSB auto-increment flag adjustment; all codec logic is in `pcm512x.c`.
