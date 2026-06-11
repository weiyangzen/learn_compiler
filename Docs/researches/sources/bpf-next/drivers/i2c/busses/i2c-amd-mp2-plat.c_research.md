# Research: sources/bpf-next/drivers/i2c/busses/i2c-amd-mp2-plat.c

Source group: `group-001906-1e1ab6e3a03c`
Grouped report: `Docs/researches/groups/group-001906-1e1ab6e3a03c_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-amd-mp2-plat.c`
Purpose: per-bus platform-side adapter driver for AMD MP2. It discovers ACPI-described buses, binds them to the shared PCI backend, maps I2C messages to MP2 commands, handles completion waiting, and exposes a normal `struct i2c_adapter`.

Important symbols: `struct amd_i2c_dev`, DMA helpers, `i2c_amd_xfer_msg()`, `i2c_amd_check_cmd_completion()`, bus enable/disable helpers, ACPI speed mapping, and probe/remove. Dependencies: `i2c-amd-mp2.h`, ACPI UID and speed helpers, runtime PM wrappers from the PCI half, and I2C core registration. Integration role: upper half of the MP2 split driver; creates the actual Linux adapters bus 0/1. Risks/study notes: probe assumes a single MP2 PCI device system-wide and defers otherwise; messages larger than 32 bytes switch to DMA; remove path nulls `mp2_dev` under bus lock so in-flight users can fail safely instead of touching freed backend state.
