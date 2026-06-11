# Research: sources/bpf-next/sound/soc/codecs/sigmadsp-i2c.c

Source group: `group-004319-e06129c17103`
Grouped report: `Docs/researches/groups/group-004319-e06129c17103_research.md`

## `sources/bpf-next/sound/soc/codecs/sigmadsp-i2c.c`
Purpose: Transport adapter that binds generic SigmaDSP firmware-loading logic to raw I2C transactions. Important symbols: `sigmadsp_write_i2c()` writes big-endian 16-bit DSP address plus payload via `i2c_master_send`, `sigmadsp_read_i2c()` uses a two-message transfer, and `devm_sigmadsp_init_i2c()` fills `struct sigmadsp` function pointers. Integration: codec drivers that own an I2C-connected SigmaDSP can call the exported initializer and then use generic attach/setup helpers from `sigmadsp.c`. Risks/study notes: write path ignores short writes and only checks `< 0`, so transport semantics rely on `i2c_master_send()` behavior; addressing is always 16-bit big-endian.
