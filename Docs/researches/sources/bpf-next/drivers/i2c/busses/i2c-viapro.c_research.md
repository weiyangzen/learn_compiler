# Research: sources/bpf-next/drivers/i2c/busses/i2c-viapro.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-viapro.c`
- Purpose: VIA SMBus host controller driver for multiple southbridge generations, exposing SMBus operations rather than generic raw I2C master transfers.
- Important symbols/config: SMBus register window (`SMBHST*`, `SMBBLKDAT`), transaction type constants (`VT596_*`), module params `force` and `force_addr`, and feature flag `FEATURE_I2CBLOCK`.
- Dependencies: PCI config space, ACPI region conflict checks, legacy I/O port access, and `i2c_algorithm.smbus_xfer`.
- Integration role: `probe()` discovers/forces SMBus base, optionally enables the controller in PCI config, determines block-transaction capability by device/revision, registers the adapter, then deliberately returns `-ENODEV` so other PCI drivers can still bind the device.
- Risks: force-enabling and force-address programming are explicitly dangerous; global singleton state (`vt596_smba`, `vt596_pdev`, `vt596_adapter`) assumes one controller only.
- Study notes: `vt596_transaction()` is the critical polling engine; all higher-level SMBus op variants in `vt596_access()` reduce to programming registers then invoking that helper.
