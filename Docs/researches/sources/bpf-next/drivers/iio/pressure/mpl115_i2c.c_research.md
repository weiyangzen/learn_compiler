# Research: sources/bpf-next/drivers/iio/pressure/mpl115_i2c.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/mpl115_i2c.c`
- Purpose: I2C frontend for MPL115A2.
- Key symbols: `mpl115_i2c_read()` uses `i2c_smbus_read_word_swapped()`, `mpl115_i2c_write()` uses `i2c_smbus_write_byte_data()`, and `mpl115_i2c_probe()` requires `I2C_FUNC_SMBUS_WORD_DATA`.
- Dependencies/integration: passes `mpl115_i2c_ops` into shared `mpl115_probe()`; wires shared PM ops via `pm_ptr(&mpl115_dev_pm_ops)`.
- Risks/study notes: `id->name` is used as the IIO device name, so device-ID matching is the naming source for this transport.
