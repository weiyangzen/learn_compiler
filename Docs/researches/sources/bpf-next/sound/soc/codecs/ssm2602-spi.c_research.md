# Research: sources/bpf-next/sound/soc/codecs/ssm2602-spi.c

Source group: `group-004320-4ba96806cd2c`
Grouped report: `Docs/researches/groups/group-004320-4ba96806cd2c_research.md`

## `sources/bpf-next/sound/soc/codecs/ssm2602-spi.c`
- Purpose: SPI transport glue for SSM2602.
- Important symbols/config: `ssm2602_spi_probe()` always passes type `SSM2602` and a SPI regmap into `ssm2602_probe()`; OF match is `"adi,ssm2602"`.
- Dependencies/integration/risks/study notes: simplest possible wrapper; unlike the I2C path there is no type multiplexing and no special logic beyond bus selection.
