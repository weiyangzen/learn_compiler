# Research: sources/bpf-next/sound/soc/codecs/wm8731-spi.c

Source group: `group-004336-e43ba783d8d4`
Grouped report: `Docs/researches/groups/group-004336-e43ba783d8d4_research.md`

## `sources/bpf-next/sound/soc/codecs/wm8731-spi.c`
- Purpose: SPI transport shim for the shared WM8731 codec core.
- Important symbols: `wm8731_spi_probe()` mirrors the I2C path with `devm_regmap_init_spi()` and shared `wm8731_init()`.
- Integration role: Registers a `module_spi_driver()` instance for `"wm8731"` while reusing the common component/DAI implementation.
- Dependencies: SPI core, exported `wm8731_regmap` and `wm8731_init()`, OF compatible `"wlf,wm8731"`.
- Risks/study notes: Same split-driver pattern as the I2C file; useful when tracing how bus-specific state reaches the shared core.
