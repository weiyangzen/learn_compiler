# Research: sources/bpf-next/drivers/input/rmi4/rmi_i2c.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_i2c.c`
- Purpose: I2C transport driver for RMI devices with 16-bit register space paged through register `0xff`.
- Important symbols: `struct rmi_i2c_xport`, `rmi_set_page()`, `rmi_i2c_{read,write}_block()`, regulator setup in probe, and PM callbacks that pair regulator power sequencing with `rmi_driver_suspend/resume`.
- Dependencies: I2C core, regulator bulk API, device tree property `syna,startup-delay-ms`, transport registration APIs from `rmi_driver.h`.
- Integration role: lowest transport layer translating generic RMI block operations into paged I2C transactions and handling power rails.
- Risks: write path reallocates the TX buffer on demand under lock; page tracking is mutable shared state; suspend/resume error messages say “resume” in suspend paths, which is harmless but misleading for debugging.
- Study notes: the page-select abstraction is the key mechanism. The transport exposes only `read_block` and `write_block`; everything higher-level is transport-agnostic.
