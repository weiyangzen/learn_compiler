# Research: sources/bpf-next/drivers/char/tpm/st33zp24/i2c.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/st33zp24/i2c.c`
- Provides the ST33ZP24 I2C transport implementation and registers an `i2c_driver`.
- Key symbols: `struct st33zp24_i2c_phy`, `write8_reg()`, `read8_reg()`, `i2c_phy_ops`, `st33zp24_i2c_probe()/remove()`, plus OF/ACPI/I2C ID tables.
- Dependencies: I2C master send/recv APIs, shared ST33 core entry points `st33zp24_probe()`/`st33zp24_remove()`, and PM hooks from the core file.
- Integration role: adapts ST33 register access to the bus protocol, then delegates all TPM semantics to `st33zp24.c`.
- Risks/study notes: read path depends on writing a dummy byte and treats successful pre-read as exactly 2 bytes sent; short transfers and adapter quirks matter here.
