# Research: sources/bpf-next/include/linux/ulpi/driver.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/ulpi/driver.h`
Purpose: driver-model layer for ULPI PHY devices. Key pieces are `struct ulpi`, `struct ulpi_driver`, `to_ulpi_dev`, `ulpi_set_drvdata`/`ulpi_get_drvdata`, registration helpers, and `ulpi_read`/`ulpi_write` accessors. Dependencies are the generic device model and `mod_devicetable` ULPI IDs; it integrates PHY-specific drivers with a bus-like registration flow. Study note: the header splits generic access (`ops` on `struct ulpi`) from driver binding, so readers should pair it with `ulpi/interface.h`.
