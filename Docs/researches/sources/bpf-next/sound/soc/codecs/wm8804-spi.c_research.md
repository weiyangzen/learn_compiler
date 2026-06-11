# Research: sources/bpf-next/sound/soc/codecs/wm8804-spi.c

Source group: `group-004337-4f7b935de94d`
Grouped report: `Docs/researches/groups/group-004337-4f7b935de94d_research.md`

## `sources/bpf-next/sound/soc/codecs/wm8804-spi.c`
- SPI transport wrapper for the shared WM8804 core, parallel to the I2C variant.
- `wm8804_spi_probe()` builds an SPI regmap using `wm8804_regmap_config`, then calls `wm8804_probe()`. Remove path calls `wm8804_remove()`.
- Integration role: registers the SPI driver, OF-compatible `wlf,wm8804`, and runtime PM hooks through exported `wm8804_pm`.
- Dependencies: SPI core, regmap, shared WM8804 core API.
- Risks: same shared-core dependency as the I2C file; unlike the I2C wrapper, there is no ACPI or legacy ID table here.
- Study note: useful mainly for understanding transport split and why `wm8804.c` exports both probe/remove and regmap config.
