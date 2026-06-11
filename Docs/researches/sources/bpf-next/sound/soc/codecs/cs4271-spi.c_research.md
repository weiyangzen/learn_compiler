# Research: sources/bpf-next/sound/soc/codecs/cs4271-spi.c

Source group: `group-004277-a20d43f73811`
Grouped report: `Docs/researches/groups/group-004277-a20d43f73811_research.md`

## `sources/bpf-next/sound/soc/codecs/cs4271-spi.c`
- Purpose: SPI transport shim for the shared CS4271 codec core.
- Important symbols/config: clones `cs4271_regmap_config`, overrides `reg_bits = 16`, `read_flag_mask = 0x21`, and `write_flag_mask = 0x20`, then delegates to `cs4271_probe()`.
- Dependencies: SPI core plus shared CS4271 codec core.
- Integration role: encapsulates SPI protocol framing differences while reusing the same codec implementation and DAI/component registration.
- Risks: SPI framing is entirely encoded in the local regmap overrides; any protocol mismatch would affect all accesses because the shared core never special-cases SPI.
- Study notes: there is no explicit `spi_device_id` table here; matching relies on driver name and OF data.
