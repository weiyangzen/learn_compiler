# Research: sources/bpf-next/drivers/media/pci/saa7164/saa7164-api.c

Source group: `group-002173-69150f13d0d2`
Grouped report: `Docs/researches/groups/group-002173-69150f13d0d2_research.md`

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-api.c`
Implements the firmware-facing control API: firmware status/debug, encoder and VBI format negotiation, audio/video muxing and user controls, DIF setup, descriptor parsing, GPIO writes, EEPROM and virtual-I2C register access. Key symbols are `saa7164_cmd_send()` call sites, `saa7164_api_set_encoder()/get_encoder()`, `saa7164_api_configure_dif()/initialize_dif()`, `saa7164_api_dump_subdevs()/enum_subdevs()`, and `saa7164_api_i2c_read()/write()`; it depends on the command bus, board/unit metadata, many firmware descriptor structs, and port state cached in `struct saa7164_port`. Risks/study notes: much behavior is firmware-protocol driven and tableless, `BUG()` is used for impossible control values, many paths log errors but keep going, and descriptor parsing is central to correct BAR/buffer layout initialization.
