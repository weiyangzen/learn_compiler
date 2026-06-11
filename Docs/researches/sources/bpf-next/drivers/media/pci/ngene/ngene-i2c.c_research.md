# Research: sources/bpf-next/drivers/media/pci/ngene/ngene-i2c.c

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/ngene/ngene-i2c.c`
- Purpose: implements the nGene firmware-mediated I2C master adapter API.
- Important symbols/config: command wrappers `ngene_command_i2c_read()` and `ngene_command_i2c_write()`, optional bus muxing via GPIO in `ngene_i2c_set_bus()`, `ngene_i2c_master_xfer()`, and `ngene_i2c_algo`.
- Dependencies/integration: depends on `ngene_command()` and `ngene_command_gpio_set()` from `ngene-core.c`; per-channel adapters are created by `ngene_i2c_init()` and then used heavily by `ngene-cards.c`.
- Risks/study notes: supported transaction patterns are narrow: write, read, or write-then-read; anything else returns `-EIO`; correctness depends on firmware command semantics rather than direct bus control, so debugging physical-bus issues requires following both driver and firmware protocol.
